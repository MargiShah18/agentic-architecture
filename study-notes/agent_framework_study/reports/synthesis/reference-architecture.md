# Reference Architecture: Best-of-Breed Agent Framework

## Vision

This reference architecture describes a **composite agent platform** that keeps **cognition at the edges** (embedded runtimes, adapters, or CLIs) while the harness owns **durability, policy, observability, and recovery**. It merges Hermes Agent’s **provider-faithful wire handling and API resilience**, OpenClaw’s **typed boundaries, transcript integrity, and structured agent telemetry**, and Paperclip’s **claim-based scheduling, normalized run lifecycle, and multi-tenant coordination primitives**. The outcome is an agent stack that is **debuggable under production load**, **safe to extend**, and **honest about where reasoning lives**—without collapsing into a single god-object loop or a pile of untyped JSON.

## Design Principles

1. **Single writer to durable truth** — Whether the substrate is SQLite, JSONL + session index, or PostgreSQL, one API path must own append ordering, tool-result pairing, and compaction visibility (OpenClaw’s `SessionManager` + Paperclip’s run/event append patterns).
2. **Types at boundaries, pragmatism in the hot path** — Validate config, RPC, and persistence with **Zod** (or equivalent); use **TypedDict** / narrow types for message shapes where the compiler can help; accept provider-shaped payloads only after normalization (OpenClaw + Paperclip hybrid typing over Hermes’ dict-only core).
3. **Classify, then recover** — Map failures to a **small taxonomy** (transient, auth, context, transport, tool, policy) before choosing backoff, compression, credential rotation, or user-visible fallback (Hermes’ `classify_api_error` / `FailoverReason` pattern).
4. **Ephemeral injections never poison persistence** — Fork or copy message lists for API-time-only content so caches, logs, and replays stay stable (Hermes’ `api_messages` vs `messages` split).
5. **Observability is a first-class contract** — Every run gets stable identifiers, monotonic sequencing for streamed events, and a **persisted forensic timeline** that does not depend on in-memory fanout alone (OpenClaw `runId`/`seq` + Paperclip `appendRunEvent`).
6. **Tools are policy chokepoints** — Registration is not enough; normalize parameters, enforce policy tiers, run **pre-call hooks** (approval, loop detection), then execute (OpenClaw tool pipeline + Hermes agent-loop-only tool boundary).
7. **Multi-agent is explicit and bounded** — Depth caps, blocked tools in children, separate budgets, and imperative lifecycle (spawn / steer / kill) beat implicit swarms (Hermes delegation + OpenClaw subagent registry + Paperclip issue mutex for product-level coordination).
8. **Isolation tier matches threat model** — Prefer subprocess boundaries and capability-gated RPC for extensions; add optional Docker/remote sandboxes where operators can pay the complexity cost (Paperclip workers + OpenClaw optional Docker + Hermes `execute_code` RPC child).

## Architecture Layers

### Layer 1: Data Substrate

**Goal:** Stable replay, minimal silent drift, and operator-friendly config without sacrificing velocity.

**What to adopt from each framework**

- **Hermes Agent:** OpenAI-shaped **message lists** as the mental model for provider parity; **`msg.copy()`** discipline for injections; deep-merge YAML over code defaults for rapid iteration.
- **OpenClaw:** **JSON5 + Zod** for human-editable config; **atomic JSON writes**; **`SessionManager.appendMessage`** as the sole transcript mutation path; tool-result **guards** before persistence.
- **Paperclip:** **PostgreSQL + Drizzle** as the system of record for runs and workflow locks; **normalized adapter outcomes** (`AdapterExecutionResult` vocabulary); shared package for types/constants across CLI/UI/server.

**Recommended primitives**

- Boundary schemas: **Zod** (config, RPC, plugin manifests) with explicit legacy/policy passes where needed.
- Hot-path messages: **TypedDict** or lightweight validator (optional Pydantic models) aligned to OpenAI message shapes—not raw `Dict[str, Any]` forever.
- Durability: pick **one** primary store pattern: (a) SQLite/JSONL for single-node agents, or (b) Postgres rows + append-only events for multi-worker fleets; avoid dual “live vs DB” as the only source of truth without reconciliation rules.

---

### Layer 2: Execution Engine

**Goal:** Predictable concurrency, clean shutdown, and fairness under mixed workloads.

**What to adopt from each framework**

- **Hermes Agent:** **ThreadPoolExecutor** for bounded parallel tool batches with **explicit heuristics** (JSON-parseable args, blocklists, allowlists) instead of blind fan-out.
- **OpenClaw:** **async/await** end-to-end in the harness; **command lanes** with max concurrency; **draining** semantics and gateway queue behavior for restarts; **void** accept-path dispatch paired with idempotency keys.
- **Paperclip:** **`claimQueuedRun`** with budget/concurrency gates; **orphan reap** and **process-loss retry**; **issue-level mutex** and deferred promotion for multi-tenant fairness.

**Recommended patterns**

- Interactive gateway: **OpenClaw-style** lanes + draining + idempotent RPC dedupe.
- Fleet / product scheduler: **Paperclip-style** DB claims + heartbeat ticks + startup recovery.
- CPU/tool isolation inside a sync-friendly core: **Hermes-style** executor bridging only at **documented** seams (avoid nested-loop async footguns).

---

### Layer 3: Component Model

**Goal:** Extensions that do not require forking the orchestrator; governance that scales past one repo.

**What to adopt from each framework**

- **Hermes Agent:** **Hooks** (`pre_llm_call`, `pre_tool_call`, `post_tool_call`, session lifecycle) and **pip entry-point plugins**—low ceremony for contributors.
- **OpenClaw:** **`PluginRegistry`** with **diagnostics**, **cache-safe activation** rules (`activate:false ⇒ cache:false`), and **tool factories** `(ctx) => tool` for contextual wiring.
- **Paperclip:** **`ServerAdapterModule`** as a **thin cognitive boundary**; **`definePlugin`** + **capability-gated JSON-RPC** to workers; **registry merge** with **builtin fallback** for safe rollback.

**Recommended patterns**

- Split **policy shell** (gateway / heartbeat) from **cognitive runtime** (embedded pi, `AIAgent`, or external CLI)—avoid a single **god-object** (`AIAgent`-scale) owning all branches.
- Prefer **explicit constructor/context objects** over **global registries** for anything security-sensitive or multi-tenant; if globals exist (events, queues), **namespace per process** and document horizontal-scale limits (OpenClaw lesson).

---

### Layer 4: Resilience Layer

**Goal:** Survive flaky networks, partial failures, and operator mistakes without corrupting state.

**What to adopt from each framework**

- **Hermes Agent:** **API error taxonomy** → compress / backoff / rotate / fallback; **jittered_backoff**; **stream-by-default** for health and interrupts; **checkpoints** before destructive tools.
- **OpenClaw:** **Outer retry loop** with hard cap; **tool-loop circuit breakers**; user-visible handling for overflow and rate limits without clobbering partial successes; **targeted errno retries** (e.g. spawn) instead of universal blind retry.
- **Paperclip:** **Normalized terminal statuses**; nested try/catch so telemetry persistence cannot drop signals; **single automatic retry** on tracked process loss with orphan reap as backstop.

**Recommended patterns**

- **LLM path:** Hermes-style classification + bounded recovery actions.
- **Tool path:** OpenClaw-style **blocked** results from detectors + structured tool error payloads (Hermes-style JSON tool errors).
- **Process path:** Paperclip-style **claim/reap/retry** plus OpenClaw-style **draining** for controlled shutdown.

---

### Layer 5: Control Loop

**Goal:** Predictable agent behavior with operational termination—not infinite “helpful” spinning.

**What to adopt from each framework**

- **Hermes Agent:** Classic **ReAct** with **intra-turn** dedupe and delegate caps; **grace call** when budget is tight; **continuation/thinking-recovery** harness patches for provider quirks.
- **OpenClaw:** **Outer `while`** with **`MAX_RUN_LOOP_ITERATIONS`**; **Zod-configured loop detectors** (`genericRepeat`, `knownPollNoProgress`, `pingPong`) at **`before_tool_call`**; duplicate suppression in subscriptions.
- **Paperclip:** Treat each server invocation as **one bounded execution**; push **multi-turn loops** into adapters/CLIs with explicit **max-turns**, timeouts, and session clear/resume—keeps the harness honest about scope.

**Recommended patterns**

- Default cognitive shape: **ReAct inside the runtime** (Hermes/OpenClaw), wrapped by **hard outer caps** (OpenClaw).
- Add **semantic loop detection** at tool boundaries (OpenClaw), not only intra-turn string heuristics (Hermes).
- For **B2B workflow** agents, prefer **Paperclip’s single-shot run FSM** at the platform edge and optionally chain runs in the product layer.

---

### Layer 6: Memory System

**Goal:** Stable prefix for caching, controlled recall, and lossy compaction only when instrumented.

**What to adopt from each framework**

- **Hermes Agent:** **Cached vs ephemeral system prompt** layering; **prefetch/plugin recall** merged into the **current user message copy**; **`ContextEngine`** plug-in with **cheap-first** pipeline (prune → protect head/tail → summarize) and explicit “summarized ≠ instructions” warnings.
- **OpenClaw:** **Context engine** `assemble` / `compact` / `afterTurn` with **token budgets**; transcript repair and **truncate oversized tool results** preemptively; stable/volatile cache boundary in system prompt construction.
- **Paperclip:** **`contextSnapshot` + wake deltas + handoff markdown** as **durable, server-mediated** short-term memory; adapter-managed native session compaction where the provider owns the transcript.

**Recommended patterns**

- **Three-tier mental model:** (1) stable system prefix, (2) working transcript with explicit repair rules, (3) durable product/session snapshot outside the provider when needed (merge Hermes + OpenClaw + Paperclip).
- Never silently “fix” transcripts without **audit artifacts** (OpenClaw guard + Paperclip run events).

---

### Layer 7: Tool Interface

**Goal:** Fast author ergonomics without sacrificing policy, isolation, or testability.

**What to adopt from each framework**

- **Hermes Agent:** **Callable + JSON Schema** with **`ToolEntry`** metadata; **agent-loop-only** tools blocked outside full agent context; **parallel batch** policy for safe I/O tools.
- **OpenClaw:** **`AgentTool`** objects with **TypeBox** (or JSON Schema) schemas; **`normalizeToolParameters`**; **`applyToolPolicyPipeline`**; **`wrapToolWithBeforeToolCallHook`**; MCP materialization for runs.
- **Paperclip:** **Decode tool traces at the adapter boundary** to **`TranscriptEntry`**; **MCP tools** as a typed external integration plane; keep **native tool definitions** close to the provider CLI where they are executed.

**Recommended patterns**

- In-process tools: **OpenClaw-style pipeline** (policy → normalize → hook → execute).
- **Avoid global singleton registries** for multi-tenant harnesses (Hermes anti-pattern); use **scoped registries** per session/run.
- For **CLI-hosted cognition**, treat stdout/stderr parsers as **contract-tested decoders** (Paperclip lesson).

---

### Layer 8: Harness-Model Protocol

**Goal:** One internal representation with explicit adapters per provider family, plus UI-decoupled streaming.

**What to adopt from each framework**

- **Hermes Agent:** **`api_mode` branches** (`chat_completions`, `anthropic_messages`, `codex_responses`); **sorted JSON keys** for cache stability; **`_repair_tool_call`**; stream-first calls even without consumers.
- **OpenClaw:** Composed **`streamFn`** per model with transport-aware selection; **application-level** `AgentEventStream` vocabulary; downgrade/repair paths for OpenAI Responses + reasoning edge cases.
- **Paperclip:** **`AdapterInvocationMeta`** as the cross-adapter audit spine; per-adapter wire contracts (e.g. stdin + `stream-json`) tested independently.

**Recommended patterns**

- Internal: **OpenAI-shaped transcript** + explicit shims (Hermes/OpenClaw convergence).
- External: **layered stream wrappers** with **documented ordering** and optional cache tracing stages (OpenClaw), not undocumented “last writer wins.”
- Ship **contract tests per provider** at the adapter boundary (Paperclip).

---

### Layer 9: Multi-Agent Coordination

**Goal:** Controlled blast radius, understandable supervision, and product-safe concurrency.

**What to adopt from each framework**

- **Hermes Agent:** **`delegate_task`** with **max depth 2**, **blocked tools** in children, **separate budgets**, **summarized parent-visible channel** only.
- **OpenClaw:** **`sessions_spawn` / `spawnSubagentDirect`** with **session keys + lanes**; **`registerSubagentRun`** linking; **steer/kill** controls; optional **agent-to-agent** allow/deny policy.
- **Paperclip:** **At-most-one execution per issue**, **FIFO deferred wake promotion**, DB transactions with **`SELECT … FOR UPDATE`**—coordination without assuming an LLM mesh.

**Recommended patterns**

- **LLM subagents:** OpenClaw operational controls + Hermes isolation discipline (budgets + blocked tools + summaries).
- **Human/product workflows:** Paperclip mutex + promotion queue for fairness and auditability.
- Do not rely on **implicit peer swarms** unless you add a separate coordination service with explicit contracts.

## Integration Points

```text
┌─────────────────────────────────────────────────────────────────┐
│  Ingress (RPC / CLI) — trust booleans, idempotency, validation   │
└───────────────────────────────┬─────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────┐
│  Execution Engine — lanes OR DB-claim scheduler + draining       │
└───────────────────────────────┬─────────────────────────────────┘
                                │
┌───────────────────────────────▼─────────────────────────────────┐
│  Data Substrate — config Zod/JSON5; transcript single-writer API │
└───────────────────────────────┬─────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐     ┌─────────────────┐     ┌──────────────────┐
│ Memory /      │     │ Control Loop    │     │ Tool Interface   │
│ ContextEngine │◄───►│ (runtime ReAct  │◄───►│ (policy pipeline │
│ + snapshots   │     │  + outer caps)  │     │  + loop detect)   │
└───────┬───────┘     └────────┬────────┘     └────────┬─────────┘
        │                      │                       │
        └──────────────────────┼───────────────────────┘
                               │
                ┌──────────────▼──────────────┐
                │ Harness-Model Protocol      │
                │ (streamFn / adapters /      │
                │  repair + provider branches)│
                └──────────────┬──────────────┘
                               │
                ┌──────────────▼──────────────┐
                │ Resilience + Isolation      │
                │ (taxonomy, sandbox tiers)   │
                └──────────────┬──────────────┘
                               │
                ┌──────────────▼──────────────┐
                │ Telemetry + Forensics       │
                │ (seq events + run timeline) │
                └─────────────────────────────┘
```

**Critical handshakes:** transcript append → compaction → provider call must preserve **tool pairing invariants**; tool execution → event emission must carry **runId + monotonic seq** (or DB event order) for UI and postmortems; injections into prompts must flow through the **ephemeral fork** path, not the persisted log path.

## Migration Path

### From Hermes Agent

1. Introduce **message boundary types** (`TypedDict` or pydantic models) on the hot path; keep OpenAI shapes underneath.
2. Replace **global tool registry** with **session-scoped registries** for tests and multi-tenant modes; keep import-time registration only for safe builtins.
3. Carve **`AIAgent` policies** into modules: **protocol adapter**, **tool dispatch**, **memory/context**, **resilience**—without changing outward behavior.
4. Add **OpenClaw-style agent events** (seq per run) and persist a **JSONL or SQLite timeline** even if the UI stays callback-driven.
5. Port **loop detectors** to **`pre_tool_call`** hooks; keep Hermes’ API taxonomy as the backbone of LLM retries.

### From OpenClaw

1. Document and constrain **`globalThis` singletons** behind injectable interfaces for tests; add **per-deployment namespaces** if scaling out horizontally.
2. Add **Hermes-style LLM error taxonomy** if your `streamFn` nesting has grown hard to reason about—make recovery a **small state machine**, not scattered branches.
3. For fleet deployments, add a **Paperclip-style claim/reap** layer around long runs or push run state to **Postgres** if JSONL becomes a bottleneck for concurrent workers.
4. Harden **fail-open reads** with explicit “unknown field” diagnostics in operator-facing reports.

### From Paperclip

1. If you need **first-class in-harness ReAct**, embed a runtime (OpenClaw/pi-style) **behind `adapter.execute`**, but keep the **heartbeat FSM** as the outer truth.
2. Tighten **`jsonb` evolution** with versioned schemas and migration checks; reduce reliance on **`parseObject`** alone for critical paths.
3. Add **semantic tool-loop detection** inside the embedded runtime; keep **structural mutex** for product coordination.
4. Unify **live vs persisted** event consumption with a documented **source-of-truth matrix** (when to read DB vs emitter).

## Technology Recommendations

| Concern | Recommendation |
|--------|----------------|
| Config | **JSON5** (or YAML) + **Zod** validation + explicit legacy merge passes (OpenClaw pattern) |
| Persistence (single-node) | **SQLite** sessions + **JSONL** trajectories + atomic file writes (Hermes/OpenClaw) |
| Persistence (multi-worker) | **Postgres** + Drizzle/Prisma + append-only run events + claim pattern (Paperclip) |
| Typing | TS: Zod + TypeBox/JSON Schema for tools; Python: Pydantic/TypedDict at boundaries |
| Async | Prefer **native async** in gateways; use **bounded executors** only where sync runtimes are unavoidable |
| Observability | **`runId` + monotonic `seq`**, structured logs, optional OTel; always mirror critical events to disk |
| Tool authoring | Policy-wrapped tool objects + normalization layer; MCP as optional external plane |
| Sandboxing | Subprocess baseline; optional Docker/remote; never pass secrets into untrusted child env (Hermes `execute_code` lesson) |
| Testing | **`createTestHarness`-style** factories; avoid globals in security-sensitive tests |

This architecture intentionally **does not** mandate a single language: it mandates **contracts**—typed boundaries, single-writer durability, explicit recovery taxonomy, and forensics-first telemetry—so teams can mix Python and TypeScript runtimes without mixing **sources of truth**.
