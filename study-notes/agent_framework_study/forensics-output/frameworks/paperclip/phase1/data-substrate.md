# Paperclip — Phase 1: Data Substrate Analysis

## Summary

Paperclip uses a **hybrid typing model**: canonical **TypeScript interfaces** and string-literal unions live in `@paperclipai/shared`, **Zod** validates API and configuration inputs, and the **database layer** (Drizzle + PostgreSQL `jsonb`) stores flexible blobs (`usageJson`, `resultJson`, `contextSnapshot`, adapter config). At runtime, many paths normalize unknown JSON with **`parseObject`** (non-throwing, returns `{}` for non-objects), which trades strictness for resilience. **Mutable state** is primarily **relational rows** updated in place; in-memory maps track active child processes. **Serialization** is JSON-first (DB jsonb, RPC, live events), with explicit caps on log capture.

## Codebase map reference

The map (`agent_framework_study/forensics-output/frameworks/paperclip/codebase-map.json`) describes a monorepo rooted at `paperclip/` with `cli/`, `server/`, `ui/`, `packages/shared`, `packages/db`, `packages/adapters/*`, and `packages/plugins/sdk` — execution-critical types and persistence span `packages/shared`, `packages/db`, and `server/src/services/heartbeat.ts`.

## Typing strategy

| Layer | Mechanism | Role |
|-------|-----------|------|
| Domain contracts | `interface` / `type` in `packages/shared/src/types/*` | Stable shapes for runs, runtime state, events |
| Input validation | Zod in `packages/shared/src/validators/*` and `config-schema.ts` | Request bodies, agent CRUD, instance config |
| Adapter boundary | `unknown` + `parseObject` / `asString` / `asNumber` in `@paperclipai/adapter-utils` | Defensive extraction from `adapterConfig` and run `context` |
| DB schema | Drizzle `jsonb().$type<Record<string, unknown>>()` | Typed as generic records at compile time |

Example: heartbeat run types are explicit interfaces (dates as `Date` in TS, timestamps in DB):

```10:42:paperclip/packages/shared/src/types/heartbeat.ts
export interface HeartbeatRun {
  id: string;
  companyId: string;
  agentId: string;
  invocationSource: HeartbeatInvocationSource;
  triggerDetail: WakeupTriggerDetail | null;
  status: HeartbeatRunStatus;
  startedAt: Date | null;
  finishedAt: Date | null;
  error: string | null;
  wakeupRequestId: string | null;
  exitCode: number | null;
  signal: string | null;
  usageJson: Record<string, unknown> | null;
  resultJson: Record<string, unknown> | null;
  sessionIdBefore: string | null;
  sessionIdAfter: string | null;
  logStore: string | null;
  logRef: string | null;
  logBytes: number | null;
  logSha256: string | null;
  logCompressed: boolean;
  stdoutExcerpt: string | null;
  stderrExcerpt: string | null;
  errorCode: string | null;
  externalRunId: string | null;
  processPid: number | null;
  processStartedAt: Date | null;
  retryOfRunId: string | null;
  processLossRetryCount: number;
  contextSnapshot: Record<string, unknown> | null;
  createdAt: Date;
  updatedAt: Date;
}
```

Zod for agents (adapter config is `z.record(z.unknown())` with a nested refine on `env`):

```34:45:paperclip/packages/shared/src/validators/agent.ts
const adapterConfigSchema = z.record(z.unknown()).superRefine((value, ctx) => {
  const envValue = value.env;
  if (envValue === undefined) return;
  const parsed = envConfigSchema.safeParse(envValue);
  if (!parsed.success) {
    ctx.addIssue({
      code: z.ZodIssueCode.custom,
      message: "adapterConfig.env must be a map of valid env bindings",
      path: ["env"],
    });
  }
});
```

Instance/server config uses Zod end-to-end (`config-schema.ts`):

```46:53:paperclip/packages/shared/src/config-schema.ts
export const serverConfigSchema = z.object({
  deploymentMode: z.enum(DEPLOYMENT_MODES).default("local_trusted"),
  exposure: z.enum(DEPLOYMENT_EXPOSURES).default("private"),
  host: z.string().default("127.0.0.1"),
  port: z.number().int().min(1).max(65535).default(3100),
  allowedHostnames: z.array(z.string().min(1)).default([]),
  serveUi: z.boolean().default(true),
});
```

## Core data primitives and mutability

- **Runs (`heartbeat_runs`)**: row-oriented; status and outcomes patched via `setRunStatus` (see execution report). `contextSnapshot` is **updated mid-run** when runtime services are attached (`heartbeat.ts` updates `contextSnapshot` after workspace/service resolution).
- **`parseObject`**: treats non-plain-objects as empty — immutability is not enforced; callers merge into `context` in memory then persist.

```124:129:paperclip/packages/adapter-utils/src/server-utils.ts
export function parseObject(value: unknown): Record<string, unknown> {
  if (typeof value !== "object" || value === null || Array.isArray(value)) {
    return {};
  }
  return value as Record<string, unknown>;
}
```

- **JSON parse helper**: `parseJson` returns `null` on failure (swallowed errors), another soft-validation pattern.

- **In-memory execution**: `runningProcesses` map and `activeRunExecutions` set (heartbeat) — ephemeral, cleared on reap/restart.

## Serialization patterns

1. **PostgreSQL `jsonb`** for flexible payloads on runs (`usageJson`, `resultJson`, `contextSnapshot`):

```6:41:paperclip/packages/db/src/schema/heartbeat_runs.ts
export const heartbeatRuns = pgTable(
  "heartbeat_runs",
  {
    id: uuid("id").primaryKey().defaultRandom(),
    companyId: uuid("company_id").notNull().references(() => companies.id),
    agentId: uuid("agent_id").notNull().references(() => agents.id),
    invocationSource: text("invocation_source").notNull().default("on_demand"),
    triggerDetail: text("trigger_detail"),
    status: text("status").notNull().default("queued"),
    startedAt: timestamp("started_at", { withTimezone: true }),
    finishedAt: timestamp("finished_at", { withTimezone: true }),
    error: text("error"),
    wakeupRequestId: uuid("wakeup_request_id").references(() => agentWakeupRequests.id),
    exitCode: integer("exit_code"),
    signal: text("signal"),
    usageJson: jsonb("usage_json").$type<Record<string, unknown>>(),
    resultJson: jsonb("result_json").$type<Record<string, unknown>>(),
    sessionIdBefore: text("session_id_before"),
    sessionIdAfter: text("session_id_after"),
    logStore: text("log_store"),
    logRef: text("log_ref"),
    logBytes: bigint("log_bytes", { mode: "number" }),
    logSha256: text("log_sha256"),
    logCompressed: boolean("log_compressed").notNull().default(false),
    stdoutExcerpt: text("stdout_excerpt"),
    stderrExcerpt: text("stderr_excerpt"),
    errorCode: text("error_code"),
    externalRunId: text("external_run_id"),
    processPid: integer("process_pid"),
    processStartedAt: timestamp("process_started_at", { withTimezone: true }),
    retryOfRunId: uuid("retry_of_run_id").references((): AnyPgColumn => heartbeatRuns.id, {
      onDelete: "set null",
    }),
    processLossRetryCount: integer("process_loss_retry_count").notNull().default(0),
    contextSnapshot: jsonb("context_snapshot").$type<Record<string, unknown>>(),
    createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
    updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
  },
```

2. **Adapter session codec**: serialize/deserialize `sessionParams` as records (`AdapterSessionCodec` in `packages/adapter-utils/src/types.ts`).

3. **Log capture**: stdout/stderr capped (`MAX_CAPTURE_BYTES`, `MAX_EXCERPT_BYTES` in adapter-utils) — binary-safe truncation as a serialization constraint.

## State shape and lifecycle

| Stage | Shape | Notes |
|-------|--------|------|
| Wakeup request | DB row (`agent_wakeup_requests`) | Links to eventual `runId` |
| Queued run | `heartbeat_runs.status = "queued"` | Claimed via `claimQueuedRun` |
| Running | `running` + optional `processPid` | Context may grow (`paperclipRuntimeServices`) |
| Terminal | `succeeded` / `failed` / `cancelled` / `timed_out` | `finishedAt`, `error`, `errorCode`, usage/result JSON |

Run context is loaded from DB then augmented in memory before `adapter.execute`:

```2305:2307:paperclip/server/src/services/heartbeat.ts
    const runtime = await ensureRuntimeState(agent);
    const context = parseObject(run.contextSnapshot);
    const taskKey = deriveTaskKeyWithHeartbeatFallback(context, null);
```

`setRunStatus` publishes a **live event** after mutation — UI and subscribers see a denormalized stream, not the DB row directly:

```1696:1724:paperclip/server/src/services/heartbeat.ts
  async function setRunStatus(
    runId: string,
    status: string,
    patch?: Partial<typeof heartbeatRuns.$inferInsert>,
  ) {
    const updated = await db
      .update(heartbeatRuns)
      .set({ status, ...patch, updatedAt: new Date() })
      .where(eq(heartbeatRuns.id, runId))
      .returning()
      .then((rows) => rows[0] ?? null);

    if (updated) {
      publishLiveEvent({
        companyId: updated.companyId,
        type: "heartbeat.run.status",
        payload: {
          runId: updated.id,
          agentId: updated.agentId,
          status: updated.status,
          invocationSource: updated.invocationSource,
          triggerDetail: updated.triggerDetail,
          error: updated.error ?? null,
          errorCode: updated.errorCode ?? null,
          startedAt: updated.startedAt ? new Date(updated.startedAt).toISOString() : null,
          finishedAt: updated.finishedAt ? new Date(updated.finishedAt).toISOString() : null,
        },
      });
    }

    return updated;
  }
```

## Implications

1. **Schema drift risk**: `contextSnapshot` / `resultJson` are open objects; evolution relies on convention and adapter contracts, not DB constraints.
2. **Defense in depth**: Zod at API boundaries + `parseObject` at execution boundary means **two different strictness levels** — engineers must know which path applies.
3. **Auditability**: Run lifecycle is row-based with append-only-style **run events** (`appendRunEvent`) for timeline semantics (see execution engine report).
4. **Portability**: Shared package cleanly separates **constants**, **types**, and **validators** — good for CLI/UI/server parity.
