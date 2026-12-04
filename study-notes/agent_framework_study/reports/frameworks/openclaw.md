# OpenClaw — Architectural Forensics Report

## Executive Summary

OpenClaw is a **Node.js** agent platform built around a **long-lived gateway** that exposes WebSocket/HTTP RPC, persists session state on disk, and delegates the core **ReAct-style** model–tool loop to **pi-coding-agent / pi-agent-core**. OpenClaw’s own code acts as an **orchestration and policy shell**: JSON5 + Zod configuration, plugin registries, transcript integrity, multi-provider `streamFn` adapters, resilience layers (timeouts, compaction, failover), and observability via a structured **agent event** bus with per-run sequencing.

Architecturally, the system favors **pragmatic layering over purity**: TypeScript types describe intent, **Zod** (and plugin JSON Schema) validate at boundaries, **globalThis-backed singletons** coordinate queues and events in-process, and **fire-and-forget** gateway dispatch trades synchronous RPC completion for responsiveness. Cognitive behavior is **thin at the OpenClaw layer**—most “agentic” stepping happens inside the embedded runtime—while OpenClaw owns **context assembly**, **tool wrapping** (policy, hooks, loop detection), **harness–provider protocol** shims, and **hierarchical subagents** keyed by session and lane.

Key forensic takeaway: incidents should be reconstructed from **`sessions.json` + per-session JSONL + config/audit trails + `runId`/`seq` agent events**, not from ephemeral in-memory maps alone; provider and **streamFn** wrapper ordering is a common root cause of transcript or API errors.

## Architecture Overview

- **Ingress**: Gateway validates RPC, dedupes idempotent agent requests, and dispatches work without blocking the accept path (`void` + promise handlers).
- **Execution**: Async/await throughout; **command lanes** serialize the main workflow while optional lanes allow bounded parallelism (e.g. cron); **agent events** fan out to WebSocket subscribers via listener sets (not `EventEmitter` on the hot path).
- **State**: **JSON5** config and JSON registries with **atomic writes**; **JSONL** transcripts and session metadata via **`SessionManager`** (mandatory for correct parent chains and compaction visibility).
- **Extensions**: **PluginRegistry** aggregates tools, hooks, gateway methods, diagnostics; loader caching rules prevent stale global registration; capabilities (memory, compaction, harnesses) restore from cache on reload.
- **Cognition**: **`runEmbeddedPiAgent`** wraps **`activeSession.prompt(...)`** with an outer retry loop; tools are **pi `AgentTool`** instances (often **TypeBox** schemas) passed through normalization, policy, **`before_tool_call`**, and loop detection.
- **Multi-agent**: **Supervisor tree** of subagents—tool-driven spawn (`sessions_spawn`), distinct **session keys** and **lanes**, imperative control (list/kill/steer) over registry-linked runs; optional **agent-to-agent** policy in config—not a peer swarm or blackboard core API.

## Engineering Chassis

### Data Substrate

- **Hybrid typing**: Hand-authored TypeScript (`OpenClawConfig`, `SessionEntry`, …) plus **`OpenClawSchema.safeParse`** and per-surface Zod; plugins may add **JSON Schema** for `configSchema`.
- **Persistence**: JSON for config/stores; **JSONL** transcripts; **load → merge → persist** session lifecycle (`initSessionState`); tolerant **`readSessionStoreReadOnly`** (`unknown` values) vs stricter paths elsewhere—**fail-open** reads for availability in some stores.
- **Serialization**: **JSON5** for user config; **`writeJsonAtomic`** (temp + fsync + replace); `safeParseJsonWithSchema` returns null on failure.
- **Mutability**: Wide optional `SessionEntry`; in-memory **`globalThis`** maps for agent events; no immutability enforcement at the type level.
- **Transcript integrity**: Gateway inject paths insist on **`SessionManager.appendMessage`**; raw JSONL append risks breaking parent chains and compaction summaries; **`installSessionToolResultGuard`** monkey-patches append to enforce tool-result invariants before persistence.

### Execution Engine

- **Model**: Node **async/await**; topology is **request → agent run → embedded turn loop**, not a user-authored DAG (background **`task-executor`** adds lighter workflow semantics for some tasks).
- **Concurrency**: **`command-queue`** lanes with max concurrency and **`GatewayDrainingError`** during restarts; queue runtime on **`globalThis`** (shared across bundles).
- **Dispatch**: **`dispatchAgentRunFromGateway`** → **`agentCommandFromIngress`** (explicit **`senderIsOwner`** / **`allowModelOverride`**) → **`agentCommandInternal`**; nested tools may **`runAgentStep`** (gateway client-of-self).
- **Events**: **`emitAgentEvent`** assigns monotonic **`seq` per `runId`**, enriches timestamps, optionally hides **`sessionKey` for control UI**; **`notifyListeners`** isolates subscriber failures; gateway subscriptions map events to WebSockets.
- **Observability**: Streams include `lifecycle`, `tool`, `assistant`, `error`, `compaction`, `thinking`, etc.; **`registerAgentRunContext`** + **`sweepStaleRunContexts`** TTL-guard orphaned contexts; OTel-style diagnostics live in **optional extensions**.

### Component Model

- **Plugin-first**: **`createPluginRegistry`** / **`loadOpenClawPlugins`**—discovery, manifests, **`activate:false` ⇒ `cache:false`** invariant, reentry guard; tools as objects or **`(ctx) => tool` factories**.
- **No DI container**: **`CliDeps`**, gateway **`context.deps`**, and **manual test doubles** (`__testing.setDepsForTest`); **`globalThis`** hook registrations coexist with explicit parameters—**service-locator** for cross-cutting plugin state.
- **Config**: **File-first JSON5** + Zod + legacy/secret-ref policy passes + **`materializeRuntimeConfig`**; **`applyPluginAutoEnable`** at gateway startup blends inferred activation with static config.
- **Strength for operators**: **`pluginRegistry.diagnostics`**, manifest provenance, and **`plugins.allow/deny/slots`** explain which capabilities loaded.

### Resilience

- **Boundaries**: RPC validation; **idempotency dedupe** on agent completion/error payloads; ingress **fail-fast** on missing trust booleans; best-effort **task tracking** that must not block runs.
- **User-visible fallbacks**: Context overflow and mid-turn **rate limit / overload** messages in **`agent-runner-execution`** without clobbering successful tool-level 429 text when non-error content exists.
- **Subprocesses**: **`spawnWithFallback`** with narrow **errno-based** retry (e.g. **EBADF**) and alternate spawn options—not blanket exponential backoff everywhere.
- **Sandboxing**: Optional **Docker** (CLI orchestration), **registry + file locks**, path-mapping bridges; **SSH / remote** backends—pluggable isolation, not one universal primitive.
- **Recovery**: **`runGatewayLoop`** (signals, lock release, full vs in-process restart, Launchd-oriented timing); command queue **draining** and **`waitForActiveTasks`**; optional **suspicious config read** recovery helpers.

## Cognitive Architecture

### Control Loop

- **Pattern**: **ReAct / tool-augmented chat** inside **pi-agent-core**; OpenClaw adds an **outer `while (true)`** in **`runEmbeddedPiAgent`** for retries (compaction, overflow, auth/failover, planning-only incomplete turns) with **`MAX_RUN_LOOP_ITERATIONS`** exhaustion handling.
- **OpenClaw-owned steps**: Input assembly (history sanitize, **context engine** `assemble`, hooks, images), **`activeSession.prompt(effectivePrompt)`**, pi subscription mapping to **`emitAgentEvent`**, tool wrapping with **`before_tool_call`** and **loop detection**.
- **Termination**: Run and **LLM idle** timeouts, **abort** / **`sessions_yield`**, compaction waits, **tool-loop critical block**, rate-limit rotation caps—**operational** termination rather than a separate reflection agent.
- **Loop detection**: Zod-configured detectors (**`genericRepeat`**, **`knownPollNoProgress`**, **`pingPong`**) with thresholds; **`detectToolCallLoop`** at **`before_tool_call`** can return **`blocked: true`**; separate **duplicate messaging** suppression in pi subscription.

### Memory System

- **Three mechanisms**: (1) **System prompt** (`buildAgentSystemPrompt` / `buildEmbeddedSystemPrompt`) with stable/volatile **cache boundary**; (2) **Transcript-backed working memory**—sanitize, **`validateReplayTurns`**, heartbeat filter, **`limitHistoryTurns`**, image pruning, tool pair repair; (3) optional **`ContextEngine`** (`assemble` / `compact` / `afterTurn`) with **`contextTokenBudget`**.
- **Eviction / reduction**: Sliding turn window, structural drops, **`truncateOversizedToolResultsInSessionManager`** on preemptive overflow, **compaction** (SDK + hooks; engine may **`ownsCompaction`**); **RAG / vector** via plugins + context engine, not a single core DB API.
- **Tiers**: In-process **working** (`SessionManager` / agent messages); **session** files on disk; **long-term** via **memory plugin capability** (prompt builders, flush plans, corpus supplements—restored from plugin cache per Phase 1 loader).

### Tool Interface

- **Modeling**: **`AgentTool`** from **pi-agent-core**; **`AnyAgentTool`** with **TypeBox** parameter schemas in first-party tools; Zod for **runtime config** of tools, not typically per-tool params on the hot path.
- **Pipeline**: **`normalizeToolParameters`** per provider quirks; **`splitSdkTools`** (built-in vs custom); **client-hosted tools** via **`toClientToolDefinitions`**; **`applyToolPolicyPipeline`** (profile/global/agent/group/sandbox/subagent); **`wrapToolWithBeforeToolCallHook`**.
- **Registration**: **`createOpenClawCodingTools`**, plugin **`registerTool`**, MCP bundle materialization for runs.
- **Errors**: **`pi-tool-definition-adapter`** formats failures; outer **run retries** are driven by model/overflow/failover—not automatic per-tool re-prompt loops.

### Harness-Model Protocol

- **Harness**: Embedded pi session + layered **`streamFn`** (idle timeout, transcript repair, sensitive stop-reason handling, optional Google prompt cache adapter).
- **Wire format**: Branch on **`model.api`** (`anthropic-messages`, `openai-responses`, Azure variants, …); **`registerProviderStreamForModel`** prefers plugin stream fn then **`createTransportAwareStreamFnForModel`**.
- **Transcript hygiene**: Sanitize tool call IDs, trim names, **OpenAI Responses downgrade** for incompatible function-call + reasoning pairs; Anthropic argument repair / xAI HTML-entity gates; **non-transparent** tool name remaps on some transports (documented in code comments).
- **Application streaming**: **`subscribeEmbeddedPiSession`** → **`AgentEventStream`** vocabulary decouples UI from provider specifics; thinking tag scanning in embedded subscribe module.

### Multi-Agent Coordination

- **Model**: **Hierarchical supervisor tree**—**`resolveSubagentController`** (main vs subagent, **`controlScope`: `"children"` | `"none"`** from stored capabilities).
- **Handoff**: **`sessions_spawn`** / **`spawnSubagentDirect`** with runtime (**`subagent`** vs **`acp`**), thread/mode/cleanup/sandbox/**`streamTo`** (e.g. parent streaming for ACP); **`registerSubagentRun`** links parent run to child session.
- **Communication**: **Gateway `agent` RPC**, **`callGateway` from tools**, **agent events**—not a generic P2P agent market; configurable **`tools.agentToAgent`** allow/deny lists.
- **Loop prevention**: Per-session serialization, shared **tool-loop detection** for nested/client tools, steer/duplicate guards in subscription, **`killSubagentRun`** (abort embedded run, clear queues).

## Strengths

- **Atomic JSON writes** and a **single transcript mutation API** (`SessionManager`) aligned with compaction and tool invariants.
- **Clear extension surfaces**: plugin registry for tools/hooks/gateway methods with **diagnostics** and **cache-safe activation rules**.
- **Structured observability**: **`runId` + monotonic `seq`** on agent events; rich stream taxonomy for UI and forensics.
- **Provider pragmatism**: Central **`streamFn`** composition with explicit branches for known API quirks; normalized application events shield consumers.
- **Operational guardrails**: Outer retry cap, timeouts, compaction-on-failure paths, **tool-loop circuit breakers**, user-visible handling for overflow and rate limits.
- **Multi-agent clarity**: **Explicit spawn tool** and supervisor semantics vs implicit swarms.
- **Layered tool security**: Policy → normalize → **`before_tool_call`** (approval/block) → execution—one chokepoint for policy and telemetry.

## Weaknesses & Anti-Patterns

- **Process-scoped singletons** (events, command queue, plugin globals) complicate **horizontal scale**, **parallel tests**, and **hot reload** reasoning.
- **Fire-and-forget gateway dispatch** forces clients to rely on **dedupe keys, run IDs, and event streams** rather than a single synchronous completion frame.
- **Tolerant session store parsing** can let **unexpected fields** flow until stricter write paths materialize them.
- **Heavy `streamFn` nesting** makes “last writer” on messages hard to trace without debug **`cacheTrace`** stages.
- **Docker / path-bridge sandboxing** depends on correct host setup—misconfiguration shows as tooling errors, not automatic containment upgrades.
- **Subagent in-memory registries** may **desync** from disk after crashes—run records must be validated against session files.
- **Schema normalization per provider** can cause subtle tool validation or “tool not found” mismatches—forensics must capture **normalized** diagnostics.

## Best Practices Worth Adopting

- **JSON5 + Zod + legacy/policy passes** for operator-friendly config with strict activation semantics.
- **Idempotent RPC dedupe** paired with explicit **draining** and lane-based queues for controlled shutdown.
- **Transcript tool-result guard** to prevent provider 400s from orphaned tool calls.
- **Agent event bus** with **per-run sequence numbers** and subscriber **try/catch** isolation.
- **Plugin loader rule**: non-activating loads must disable cache to avoid **global command registry divergence**.
- **Context engine interface** to add RAG, budgeting, and custom compaction without forking the runner.
- **Explicit trust booleans** at ingress (`senderIsOwner`, `allowModelOverride`) to fail closed on ambiguous callers.
- **Targeted low-level retries** (spawn errno) instead of universal blind retries on all failures.

## Key Metrics

| Metric | Value / characterization |
|--------|---------------------------|
| **Primary language** | TypeScript |
| **Approx. LOC (tracked `src/**/*.ts`+`.tsx`, git snapshot)** | ~1.28M lines across ~6.5k files |
| **Runtime** | Node.js |
| **Typing strategy** | TypeScript types + **Zod** at boundaries; plugin **JSON Schema** for config; tool params often **TypeBox** → normalized JSON Schema |
| **Async / concurrency model** | **async/await**; in-process **command lanes**; global queue singleton; **`void` dispatch** for non-blocking gateway accept |
| **Config format** | **JSON5** on disk |
| **Persistent session artifacts** | **`sessions.json`** + per-session **`.jsonl`** under agent dirs (per docs); atomic JSON for stores/registries |
| **Core agent loop runtime** | **pi-coding-agent / pi-agent-core** (embedded) |
| **IPC / transport** | WebSocket + HTTP RPC gateway; MCP HTTP loopback |
| **Event model** | Custom listener **`Set`**, not core **`EventEmitter`** on hot path |
| **Sandbox options** | **Docker** (primary), **SSH/remote** backends; registry + locks |
| **Multi-agent style** | **Hierarchical subagents** (session key + lane); optional **ACP** external runtime |
