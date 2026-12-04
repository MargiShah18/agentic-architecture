# Paperclip — Phase 2: Multi-Agent Analysis

## Summary

Paperclip is a **multi-tenant, multi-agent product**, but its **core execution engine is not a peer-to-peer or market-based multi-agent LLM orchestrator**. Coordination is **predominantly supervisor-style at the data-model layer**: **issues** have an **assignee agent**, **at most one active `executionRunId`** (mutex), and **deferred wakeups** are **promoted sequentially** when execution releases. **Handoffs** are **explicit** (issue execution lock transfer + wakeup promotion) rather than router-driven LLM delegation. **State sharing** is **hybrid**: **PostgreSQL as system of record** (issues, comments, runs) plus **message-passing** style events (`publishLiveEvent`, plugin JSON-RPC). **Loop prevention** for agents is **structural** (issue execution mutex, deferred queue) rather than semantic detection of multi-agent ping-pong.

## Detailed Analysis

### Coordination model

| Pattern | Presence |
|---------|----------|
| **Supervisor / board** | **Primary.** Company/project/issue hierarchy; server schedules **heartbeat runs** per **agent** (`heartbeat.ts` queue + claim). |
| **Peer-to-peer agents** | **Not a first-class runtime pattern**—agents do not discover each other via an in-repo agent mesh. |
| **Pipeline** | **De facto** via **issue lifecycle** (wake → run → comment/artifact) and **routines** (cron triggers), but steps are **product workflows**, not a fixed DAG executor for arbitrary agent chains. |
| **Market / auction** | **Absent** in core services. |

### Handoff mechanisms

1. **Issue execution lock** — `issues.executionRunId` binds **one run** as the active executor; finishing releases it (`releaseIssueExecutionAndPromote`).

2. **Deferred wakeup promotion** — When execution ends, a **transaction** scans `agentWakeupRequests` with `status = 'deferred_issue_execution'` for the same `issueId`, validates the deferred agent is invokable, inserts a **new queued `heartbeat_run`**, and **re-locks** the issue to that run (`heartbeat.ts` 3226–3358).

3. **Assignee / overrides** — Issue-scoped `assigneeAdapterOverrides` can merge adapter config for the assignee (`heartbeat.ts` 2330–2335, 2447–2449)—**configuration handoff**, not message-based agent delegation.

### State sharing patterns

| Mechanism | Description |
|-----------|-------------|
| **Blackboard (DB)** | Issues, comments, documents, runs, costs—**shared writable state** all agents observe through APIs/skills. |
| **Message passing** | `publishLiveEvent` for UI (`live-events.ts`, Phase 1); plugin **event bus** + JSON-RPC for integrations. |
| **In-memory shared agent state** | **Not used** for cross-agent cognition; per-process maps are for **runtime execution** (e.g. active runs). |

### Communication protocol

- **Human / UI ↔ server**: REST + WebSocket live updates (architecture doc).
- **Server ↔ agent runtime**: **Adapter IPC** (stdio / HTTP / gateway WS)—**no agent-to-agent RPC** in heartbeat.
- **Plugins**: **JSON-RPC** worker protocol (`plugin-worker-manager`, Phase 1).

### Loop prevention

- **Issue mutex**: `select ... for update` on the issue row keyed by `execution_run_id` before clearing/promoting (`heartbeat.ts` 3227–3230) prevents **racy double ownership**.
- **Promotion loop**: `while (true)` skips invalid deferred agents by marking them failed and **continues** (`heartbeat.ts` 3253–3293)—bounded by DB queue contents, not infinite retry on the same row without mutation.
- **Multi-run per agent**: `maxConcurrentRuns` prevents runaway **parallel** executions for a single agent (`heartbeat.ts` 1949, 2243–2246).
- **Semantic anti-ping-pong** (e.g. two agents repeatedly reassigning each other’s tasks): **not enforced** in the execution engine; would require **product rules** or **prompt policy** outside this layer.

## Code References

```3226:3251:paperclip/server/src/services/heartbeat.ts
  async function releaseIssueExecutionAndPromote(run: typeof heartbeatRuns.$inferSelect) {
    const promotedRun = await db.transaction(async (tx) => {
      await tx.execute(
        sql`select id from issues where company_id = ${run.companyId} and execution_run_id = ${run.id} for update`,
      );

      const issue = await tx
        .select({
          id: issues.id,
          companyId: issues.companyId,
        })
        .from(issues)
        .where(and(eq(issues.companyId, run.companyId), eq(issues.executionRunId, run.id)))
        .then((rows) => rows[0] ?? null);

      if (!issue) return;

      await tx
        .update(issues)
        .set({
          executionRunId: null,
          executionAgentNameKey: null,
          executionLockedAt: null,
          updatedAt: new Date(),
        })
        .where(eq(issues.id, issue.id));
```

```3253:3293:paperclip/server/src/services/heartbeat.ts
      while (true) {
        const deferred = await tx
          .select()
          .from(agentWakeupRequests)
          .where(
            and(
              eq(agentWakeupRequests.companyId, issue.companyId),
              eq(agentWakeupRequests.status, "deferred_issue_execution"),
              sql`${agentWakeupRequests.payload} ->> 'issueId' = ${issue.id}`,
            ),
          )
          .orderBy(asc(agentWakeupRequests.requestedAt))
          .limit(1)
          .then((rows) => rows[0] ?? null);

        if (!deferred) return null;

        const deferredAgent = await tx
          .select()
          .from(agents)
          .where(eq(agents.id, deferred.agentId))
          .then((rows) => rows[0] ?? null);

        if (
          !deferredAgent ||
          deferredAgent.companyId !== issue.companyId ||
          deferredAgent.status === "paused" ||
          deferredAgent.status === "terminated" ||
          deferredAgent.status === "pending_approval"
        ) {
          await tx
            .update(agentWakeupRequests)
            .set({
              status: "failed",
              finishedAt: new Date(),
              error: "Deferred wake could not be promoted: agent is not invokable",
              updatedAt: new Date(),
            })
            .where(eq(agentWakeupRequests.id, deferred.id));
          continue;
        }
```

```3349:3357:paperclip/server/src/services/heartbeat.ts
        await tx
          .update(issues)
          .set({
            executionRunId: newRun.id,
            executionAgentNameKey: normalizeAgentNameKey(deferredAgent.name),
            executionLockedAt: now,
            updatedAt: now,
          })
          .where(eq(issues.id, issue.id));

        return newRun;
      }
```

```1941:1950:paperclip/server/src/services/heartbeat.ts
  function parseHeartbeatPolicy(agent: typeof agents.$inferSelect) {
    const runtimeConfig = parseObject(agent.runtimeConfig);
    const heartbeat = parseObject(runtimeConfig.heartbeat);

    return {
      enabled: asBoolean(heartbeat.enabled, true),
      intervalSec: Math.max(0, asNumber(heartbeat.intervalSec, 0)),
      wakeOnDemand: asBoolean(heartbeat.wakeOnDemand ?? heartbeat.wakeOnAssignment ?? heartbeat.wakeOnOnDemand ?? heartbeat.wakeOnAutomation, true),
      maxConcurrentRuns: normalizeMaxConcurrentRuns(heartbeat.maxConcurrentRuns),
    };
  }
```

## Implications

1. **“Multi-agent” in Paperclip** maps best to **workflow coordination** (issues, approvals, execution locks), **not** built-in collaborative reasoning between LLM agents.
2. **Fairness / starvation** among deferred wakes is **FIFO by `requestedAt`**; priority queues or aging policies would be a **product change**, not visible in the current promotion loop.
3. **True multi-agent LLM patterns** (router/supervisor model with shared scratchpad) would live **above** this engine (custom service) or **inside** a single adapter session—not in `heartbeat.ts`.
