# Paperclip — Phase 1: Execution Engine Analysis

## Summary

Agent work is organized as **discrete heartbeat runs** driven by a **Node.js async** stack: **PostgreSQL-backed queues**, **timer-driven scheduler ticks**, and **`void executeRun(...).catch(...)`** fire-and-forget execution with explicit in-memory guards (`activeRunExecutions`, `runningProcesses`). Topology is **not a general DAG**; it is **per-agent run queues** plus **issue-level orchestration** (promotion/release), with **routine cron** as a separate scheduler. **Events** combine **in-process `EventEmitter`** (live UI, plugin workers) and **DB-backed plugin event bus**. **Observability** includes structured logging (pino), run event rows, live SSE-style events, adapter invocation metadata appended to runs, and optional telemetry initialization.

## Concurrency model

- **Async/await** throughout services; no worker threads for the core heartbeat path.
- **Parallelism**: multiple runs per agent allowed up to `maxConcurrentRuns` (policy); `resumeQueuedRuns` claims up to available slots and launches each with detached promise:

```2248:2267:paperclip/server/src/services/heartbeat.ts
      const queuedRuns = await db
        .select()
        .from(heartbeatRuns)
        .where(and(eq(heartbeatRuns.agentId, agentId), eq(heartbeatRuns.status, "queued")))
        .orderBy(asc(heartbeatRuns.createdAt))
        .limit(availableSlots);
      if (queuedRuns.length === 0) return [];

      const claimedRuns: Array<typeof heartbeatRuns.$inferSelect> = [];
      for (const queuedRun of queuedRuns) {
        const claimed = await claimQueuedRun(queuedRun);
        if (claimed) claimedRuns.push(claimed);
      }
      if (claimedRuns.length === 0) return [];

      for (const claimedRun of claimedRuns) {
        void executeRun(claimedRun.id).catch((err) => {
          logger.error({ err, runId: claimedRun.id }, "queued heartbeat execution failed");
        });
      }
      return claimedRuns;
```

- **Claiming** avoids double execution across processes: `executeRun` re-checks status and uses `claimQueuedRun` when transitioning from `queued`.

```2272:2284:paperclip/server/src/services/heartbeat.ts
  async function executeRun(runId: string) {
    let run = await getRun(runId);
    if (!run) return;
    if (run.status !== "queued" && run.status !== "running") return;

    if (run.status === "queued") {
      const claimed = await claimQueuedRun(run);
      if (!claimed) {
        // Another worker has already claimed or finalized this run.
        return;
      }
      run = claimed;
    }

    activeRunExecutions.add(run.id);
```

- **Child processes**: adapters call `runChildProcess` (spawn + log streaming); OS process is the isolation unit for local CLIs.

## Execution topology

| Construct | Interpretation |
|-----------|----------------|
| Heartbeat run | Single **linear** execution: setup → adapter.execute → finalize |
| Agent queue | **FIFO** queued runs per agent, concurrency-limited |
| Issue execution | **Mutex-style** ownership via `executionRunId` / release + promote (transactional; see `releaseIssueExecutionAndPromote` in `heartbeat.ts`) |
| Routines | **Cron-style** triggers (separate `routineService.tickScheduledTriggers`) |
| Plugins | **Jobs** and **event handlers** (async handlers; not a DAG scheduler in core) |

The product docs (`docs/guides/agent-developer/how-agents-work.md`) describe the burst model explicitly; the code matches **FSM-like run statuses** (`queued` → `running` → terminal) rather than arbitrary graphs.

## Scheduler and driver loop

Server wires the heartbeat scheduler to **`setInterval`** when enabled:

```577:620:paperclip/server/src/index.ts
  if (config.heartbeatSchedulerEnabled) {
    const heartbeat = heartbeatService(db as any);
    const routines = routineService(db as any);

    // Reap orphaned running runs at startup while in-memory execution state is empty,
    // then resume any persisted queued runs that were waiting on the previous process.
    void heartbeat
      .reapOrphanedRuns()
      .then(() => heartbeat.resumeQueuedRuns())
      .catch((err) => {
        logger.error({ err }, "startup heartbeat recovery failed");
      });
    setInterval(() => {
      void heartbeat
        .tickTimers(new Date())
        .then((result) => {
          if (result.enqueued > 0) {
            logger.info({ ...result }, "heartbeat timer tick enqueued runs");
          }
        })
        .catch((err) => {
          logger.error({ err }, "heartbeat timer tick failed");
        });

      void routines
        .tickScheduledTriggers(new Date())
        .then((result) => {
          if (result.triggered > 0) {
            logger.info({ ...result }, "routine scheduler tick enqueued runs");
          }
        })
        .catch((err) => {
          logger.error({ err }, "routine scheduler tick failed");
        });

      // Periodically reap orphaned runs (5-min staleness threshold) and make sure
      // persisted queued work is still being driven forward.
      void heartbeat
        .reapOrphanedRuns({ staleThresholdMs: 5 * 60 * 1000 })
        .then(() => heartbeat.resumeQueuedRuns())
        .catch((err) => {
          logger.error({ err }, "periodic heartbeat recovery failed");
        });
    }, config.heartbeatSchedulerIntervalMs);
  }
```

## Event architecture

1. **Live updates (UI / API subscribers)** — global `EventEmitter` keyed by `companyId`:

```1:54:paperclip/server/src/services/live-events.ts
import { EventEmitter } from "node:events";
import type { LiveEvent, LiveEventType } from "@paperclipai/shared";

type LiveEventPayload = Record<string, unknown>;
type LiveEventListener = (event: LiveEvent) => void;

const emitter = new EventEmitter();
emitter.setMaxListeners(0);

let nextEventId = 0;

function toLiveEvent(input: {
  companyId: string;
  type: LiveEventType;
  payload?: LiveEventPayload;
}): LiveEvent {
  nextEventId += 1;
  return {
    id: nextEventId,
    companyId: input.companyId,
    type: input.type,
    createdAt: new Date().toISOString(),
    payload: input.payload ?? {},
  };
}

export function publishLiveEvent(input: {
  companyId: string;
  type: LiveEventType;
  payload?: LiveEventPayload;
}) {
  const event = toLiveEvent(input);
  emitter.emit(input.companyId, event);
  return event;
}
```

2. **Plugin workers** — JSON-RPC over stdio; `plugin-worker-manager` parses lines, dispatches responses/requests; parse failures logged, not thrown:

```429:441:paperclip/server/src/services/plugin-worker-manager.ts
  function handleLine(line: string): void {
    if (!line.trim()) return;

    let message: unknown;
    try {
      message = parseMessage(line);
    } catch (err) {
      if (err instanceof JsonRpcParseError) {
        log.warn({ rawLine: line.slice(0, 200) }, "unparseable message from worker");
      } else {
        log.warn({ err }, "error parsing worker message");
      }
      return;
    }
```

3. **Run timeline** — `appendRunEvent` inserts `heartbeat_run_events` and mirrors to live events (`heartbeat.ts`).

## Adapter invocation boundary

Execution delegates to a **registry-selected module** implementing `execute(ctx)`:

```2894:2921:paperclip/server/src/services/heartbeat.ts
      const adapter = getServerAdapter(agent.adapterType);
      const authToken = adapter.supportsLocalAgentJwt
        ? createLocalAgentJwt(agent.id, agent.companyId, agent.adapterType, run.id)
        : null;
      if (adapter.supportsLocalAgentJwt && !authToken) {
        logger.warn(
          {
            companyId: agent.companyId,
            agentId: agent.id,
            runId: run.id,
            adapterType: agent.adapterType,
          },
          "local agent jwt secret missing or invalid; running without injected PAPERCLIP_API_KEY",
        );
      }
      const adapterResult = await adapter.execute({
        runId: run.id,
        agent,
        runtime: runtimeForAdapter,
        config: runtimeConfig,
        context,
        onLog,
        onMeta: onAdapterMeta,
        onSpawn: async (meta) => {
          await persistRunProcessMetadata(run.id, meta);
        },
        authToken: authToken ?? undefined,
      });
```

`getServerAdapter` falls back to `processAdapter` for unknown types (`registry.ts`), which is a **topology safety valve** (degraded but bounded behavior).

## Observability hooks

- **Run events**: `appendRunEvent` with types like `adapter.invoke`, `lifecycle`, log streams.
- **Adapter meta**: `onAdapterMeta` records redacted invocation metadata to the run event stream (`heartbeat.ts` around 2879–2892).
- **Telemetry**: `initTelemetry` in `server/src/index.ts` (startup) — optional product telemetry client.
- **Logging**: `logger.error` / `logger.warn` on scheduler ticks, execution failures, and worker parse errors.

## Implications

1. **Event-loop fairness**: heavy adapter work runs on the main thread until `await` boundaries; CPU-bound plugin handlers could stall co-located work unless offloaded.
2. **At-least-once semantics**: queue + reclaim patterns require idempotent adapter side effects where possible.
3. **Multi-instance**: DB claiming + orphan reap suggest **multi-worker safety** is partially addressed; in-memory maps are per-process only.
4. **Debugging**: run events + live events give **two views** of the same execution — consumers should prefer the persisted event log for forensics.
