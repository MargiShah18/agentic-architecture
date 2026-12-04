# Paperclip — Architectural Forensics Report

## Executive Summary

Paperclip is a **TypeScript monorepo** (CLI, server, UI, shared packages, Drizzle-backed PostgreSQL, per-provider adapters) that treats **agent work as discrete “heartbeat runs”**: queued rows transition through an FSM (`queued` → `running` → terminal), each invocation performs **one linear** `setup → adapter.execute → finalize` path. The framework’s philosophy is **orchestration and data plane over in-process cognitive graphs**: multi-turn ReAct-style behavior, tool routing, and provider-specific wire formats live **inside external CLIs or gateways**, not in a server-side planner. The server focuses on **scheduling, budgets, session bookkeeping, issue-level mutexes, observability** (run events, live SSE-style events, pino), and **extension** via adapter registry and JSON-RPC plugins.

Key findings: **hybrid typing** (shared interfaces + Zod + defensive `parseObject`) trades some strictness for operational resilience; **resilience is layered** (normalized adapter outcomes, inner/outer catches, process-loss retry, orphan reap) but **isolation is operational** (child processes, plugin workers), not kernel-level sandboxing; **multi-agent** means **multi-tenant product coordination** (issue execution lock, deferred wakeup promotion, DB as blackboard), not peer LLM mesh orchestration.

Together, Paperclip is best understood as a **production harness** around provider runtimes: strong at **run lifecycle, audit surfaces, and product workflows**; weaker where **schema drift**, **dual event views**, and **opaque adapter internals** complicate cross-provider forensics and strict contracts.

## Architecture Overview

At a high level, **PostgreSQL** holds runs, agents, issues, sessions, and flexible `jsonb` payloads. **`heartbeat.ts`** is the execution spine: **claim** queued runs (with budget and concurrency checks), **enrich** `contextSnapshot` with workspace/issue/skills/wake data, **invoke** `getServerAdapter(agent.adapterType).execute(...)`, then **persist** outcomes, usage, session state, and timeline events. **Timers** (`setInterval`) drive heartbeat ticks and **routine** cron-style triggers; **live events** fan out UI updates via an in-process `EventEmitter` keyed by company. **Plugins** integrate through **separate worker processes** and JSON-RPC; **MCP** exposes HTTP-backed tools to **external** clients. Extension is **registry- and manifest-based** (adapters, `definePlugin`, optional external adapter merge with builtin fallback).

## Engineering Chassis

### Data Substrate

Paperclip uses a **hybrid typing model**: canonical **TypeScript** types in `@paperclipai/shared`, **Zod** for API/config and partial agent validation, **Drizzle** with **`jsonb`** for `usageJson`, `resultJson`, `contextSnapshot`, and adapter config. **`parseObject`** and **`parseJson`** normalize unknown JSON non-throwingly—resilient but **two strictness levels** coexist with Zod at boundaries. **Mutable state** is primarily **row updates** plus ephemeral maps (`runningProcesses`, `activeRunExecutions`). **Serialization** is JSON-first; log capture uses explicit byte caps. **Implications**: `contextSnapshot` / `resultJson` evolve by **convention**, not DB constraints; **`appendRunEvent`** supports audit timelines; shared **constants / types / validators** aid CLI/UI/server parity.

### Execution Engine

Execution is **Node async/await** (no worker threads on the core path), **FIFO per-agent queues** with **`maxConcurrentRuns`**, and **`void executeRun(...).catch(...)`** dispatch after **`claimQueuedRun`** for multi-process safety. Topology is **not a general DAG**: linear runs, **issue mutex** via `executionRunId`, **routines** on a separate tick, **plugins** as jobs/handlers. **Scheduler**: startup orphan reap + resume queue, periodic reap + `tickTimers` / `tickScheduledTriggers`. **Events**: company-scoped live emitter, DB-backed run events mirroring to live, plugin IPC with **parse errors logged and dropped**. **Adapter boundary**: registry selection, optional local JWT, **`processAdapter` fallback** for unknown types. **Implications**: event-loop fairness depends on adapter/plugin work; **at-least-once** queue semantics favor idempotent side effects; **multi-instance** partially addressed via DB claims—**in-memory maps are per-process**; forensics should prefer **persisted run events** over live-only streams.

### Component Model

The design favors **composition** over deep inheritance: **agents** are configured rows; **adapters** implement a shallow **`ServerAdapterModule`** (`execute` plus optional skills/session hooks); **plugins** use **`definePlugin()`** and capability-gated host clients over **JSON-RPC**. **No DI container**—**factories** (`heartbeatService(db)`) and explicit parameters; **`getServerAdapter`** at call time. **External adapters** merge with **pause/resume** and **`builtinFallbacks`** rollback. **Configuration** is hybrid: Zod **instance** config, **DB** `adapterConfig` (partially schema-bound), **manifest** plugin metadata, merged workspace policy in heartbeat. **Implications**: extension without forking; **`createTestHarness`** aligns testing with harness style; **`adapterConfig`** consistency relies on docs and adapter-local parsing; **security policy** enforced in host RPC handlers.

### Resilience

Failures map **adapter results** (exit code, timeout, `errorMessage` / `errorCode`) to terminal statuses; **throws** become `failed` with `errorCode: "adapter_failed"`; **outer catch** handles setup failures with **defensive `.catch(() => undefined)`** on persistence to avoid losing signals. **Process loss** triggers **one automatic retry** for tracked local adapters; **orphaned `running`** rows are reaped. **Sandboxing** is **OS child processes** and **plugin workers**, not seccomp/WASM. **Fallbacks**: unknown adapter → `processAdapter`; missing JWT → warn and continue; plugin **crash backoff** and optional auto-restart. **Non-fatal** paths (e.g. issue comment failures) log to stderr without flipping outcome. **Implications**: cross-adapter error normalization varies; **single process-loss retry** limits chronic flapping recovery; **dropped plugin parses** can hide corruption until logs are read; **deployment trust** must not be confused with hard multi-tenant isolation.

## Cognitive Architecture

### Control Loop

There is **no in-repo ReAct / plan-and-solve orchestrator** at the framework layer: each run is **single-shot** `adapter.execute`. **Reasoning loops** live in **spawned CLIs** (e.g. `--max-turns`, stream-json parsing). Termination combines **process timeout**, **provider max-turns** / `clearSession`, **budget gates** at claim, **concurrency caps**, **session compaction**, and **orphan/child recovery**—not harness “loop detection.” **Closest “agentic” behavior** is **prompt assembly** (bootstrap, wake delta, handoff, template) fed as **stdin** to Claude local. **Extending loops** requires **new adapters** or **external orchestration** chaining runs via API.

### Memory System

Three layers: **persisted** `contextSnapshot`; **task/agent session** via `task_sessions`, runtime, **`AdapterSessionCodec`**; **provider-native** sessions (Claude/Codex) with **adapter-managed compaction** defaults (threshold rotation often disabled). **Model context** is **structured `context` + `runtimeConfig` + env**, rendered into **prompt sections**—not server-owned `messages[]`. **Eviction**: session **rotation + handoff markdown** (run count, raw input tokens, age), **wake comment window**, **usage deltas** across runs, **stdout capture caps**—not core vector RAG. **Spend budgets** gate **invocation**, not context windows. **Wake payloads** are primary **server-mediated short-term** delta; long threads lean on **resume** and logs, not full transcripts in DB by default.

### Tool Interface

**No universal in-process tool registry** for heartbeat: capabilities are **“whatever the spawned process does.”** Tools appear as optional **`listSkills` / `syncSkills`** (filesystem skills), **stdout parsers** producing **`TranscriptEntry`** (`tool_call` / `tool_result`), and **`@paperclipai/mcp-server`** **Zod-defined MCP tools** calling the Paperclip HTTP API—for **external MCP clients**, not the adapter’s native function-calling surface. **MCP** parse errors return formatted error responses; **Claude** has a **single retry** without `--resume` on unknown session. **Implications**: security reviews center on **CLI policies**; cross-adapter forensics should **normalize transcript streams**.

### Harness-Model Protocol

The boundary is **adapter-specific**: Claude uses **stdin prompt** + **`stream-json` stdout**; HTTP adapter posts **JSON** with deployment-defined templates; OpenClaw uses **WebSocket JSON-RPC-style** frames. **Tool definitions** are **encoded inside provider CLIs**; Paperclip **decodes** to transcripts and logs. **Shared contract**: **`AdapterExecutionContext` → `AdapterExecutionResult`** with metadata (`provider`, `model`, billing). **Primitives**: `PAPERCLIP_*` env, session resume/clear, handoff markdown, **`question`** for HITL-style pauses. **Implications**: interop needs **per-adapter contract tests**; **`AdapterInvocationMeta`** is the harness audit record alongside provider logs.

### Multi-Agent Coordination

**Multi-agent** here is **supervisor/board coordination**: assignee agents, **at most one `executionRunId` per issue**, **FIFO deferred wakeup promotion** after `releaseIssueExecutionAndPromote` (transaction + `SELECT … FOR UPDATE`). **State sharing** is **PostgreSQL blackboard** plus **live/plugin messaging**—no in-memory shared cognitive state across agents. **Loop prevention** is **structural** (mutex, deferred queue, `maxConcurrentRuns`), not semantic anti-ping-pong. **Implications**: fairness for deferred wakes is **FIFO by `requestedAt`**; rich LLM multi-agent patterns belong **above** heartbeat or **inside** a single adapter session.

## Strengths

- Clear **run FSM** and **DB-backed claiming** suitable for multi-worker scenarios (with documented caveats on in-memory maps).
- **Layered observability**: structured logs, **run event timeline**, **live events**, adapter invocation metadata, optional telemetry.
- **Extension model** that supports **external adapters**, **builtin override with fallback**, and **process-isolated plugins** with capability gates.
- **Shared package** separation of types, validators, and constants for cross-surface consistency.
- **Operational resilience**: orphan reap, resume queue, process-loss retry, nested try/catch around log finalization, fire-and-forget containment on scheduler paths.
- **Product-aware execution**: issue mutex, deferred promotion, budgets, session compaction hooks, assignee overrides.
- **First-class MCP** for integrating external agent clients with a typed tool surface.

## Weaknesses & Anti-Patterns

- **Schema drift** on open `jsonb` fields (`contextSnapshot`, `resultJson`) without DB-enforced evolution.
- **Dual strictness** (Zod vs `parseObject`) requires discipline to avoid silent coercion surprises.
- **Dual views** of execution (live vs persisted)—consumers can diverge if they pick the wrong source.
- **Unknown adapter fallback** to `processAdapter` can mask misconfiguration while appearing “working.”
- **Plugin IPC parse drops** improve uptime but can **hide worker corruption** until log review.
- **CPU-heavy work** on the main event loop until await boundaries; fairness risk for co-located workloads.
- **No harness-level tool retry policy** or semantic multi-agent ping-pong prevention.
- **Security posture** is trusted-deployment and process boundaries—not strong isolation for untrusted code.

## Best Practices Worth Adopting

- Treat **adapters as the cognitive boundary** and keep the server a **thin, policy-rich harness** (budgets, concurrency, session, workflow locks).
- **Normalize adapter outcomes** into a **small terminal vocabulary** with structured `errorCode` and redaction hooks.
- **Persist a forensic event log** separate from ephemeral pub/sub fanout.
- **Claim pattern** for queued work plus **startup + periodic recovery** for orphaned state.
- **Registry + optional external merge** with explicit **builtin fallback** for safe rollback of overrides.
- **Capability-gated RPC** for extensions instead of subclassing the core server.
- **MCP (or similar) as an external integration plane** with Zod-validated tool inputs.
- **Session compaction policies** parameterized per adapter (including “adapter-managed” native sessions).

## Key Metrics

| Metric | Value / characterization |
|--------|---------------------------|
| Primary language | TypeScript (Node.js server/tooling) |
| Repository shape | Monorepo: `cli/`, `server/`, `ui/`, `packages/shared`, `packages/db`, `packages/adapters/*`, `packages/plugins/sdk`, `packages/mcp-server` |
| LOC estimate | Not enumerated in Phase 1/2 forensics artifacts |
| Typing strategy | Hybrid: shared `interface`/`type`, Zod at API/config boundaries, defensive `unknown` + `parseObject` at adapter boundaries, Drizzle `jsonb` as `Record<string, unknown>` |
| Persistence | PostgreSQL via Drizzle; flexible JSON columns for usage/result/context |
| Async / concurrency model | `async`/`await`; per-agent FIFO queue; `maxConcurrentRuns`; fire-and-forget `void` promises with explicit `.catch`; `EventEmitter` for live events |
| Isolation unit | Child processes for local adapters; separate Node workers for plugins |
| Core execution topology | Linear per-run; per-agent queues; issue mutex; cron routines; plugin jobs/handlers (not a DAG scheduler) |
| Multi-agent model | Supervisor/board + DB coordination; issue execution lock + deferred wakeup promotion |
| Cognitive loop location | Delegated to provider CLIs/gateways; server single `adapter.execute` per run |
