# Comparison Matrix: Hermes Agent vs OpenClaw vs Paperclip

## Executive Summary

These three systems occupy different layers of the “agent stack.” **Hermes Agent** is a **Python in-process harness** that owns a classic **ReAct tool loop** end-to-end: mutable chat transcripts, a global tool registry, rich provider branches (OpenAI-shaped chat, Anthropic messages, Codex Responses), and deep operational recovery (classification, backoff, compression, delegation). **OpenClaw** is a **Node gateway and policy shell** around an embedded **pi-agent-core** runtime: JSON5/Zod config, atomic disk artifacts, a structured **agent event bus** (`runId` + monotonic `seq`), and explicit tool policy plus **configurable loop detection** at the harness boundary. **Paperclip** is a **TypeScript production orchestrator**: PostgreSQL-backed run FSM, per-agent queues, adapters that delegate cognition to **external CLIs or gateways**, and observability centered on **runs and timelines** rather than an in-repo reasoning graph.

**Hermes** excels at **wire-format fidelity, provider interoperability, and layered API resilience** inside one process. **OpenClaw** excels at **operator ergonomics, transcript integrity, and forensics-friendly streaming** with clear extension diagnostics. **Paperclip** excels at **multi-tenant scheduling, audit surfaces, product workflows** (issue locks, budgets, deferred promotion), and **treating adapters as the cognitive boundary**.

---

## Engineering Chassis Comparison

### Data Substrate

| Dimension | Hermes Agent | OpenClaw | Paperclip | Best-of-Breed |
|-----------|-------------|----------|-----------|---------------|
| **Language** | Python | TypeScript (Node) | TypeScript (Node server/tooling) | **Tie by role**: Python for rapid harness iteration; TS for gateway/UI-heavy platforms. |
| **Typing Strategy** | **Hybrid, weak at core**: `List[Dict[str, Any]]` messages; `@dataclass` / dict configs at edges; Pydantic mainly in RL/eval; **no message `TypedDict`** on hot path. | **Hybrid, stronger at boundaries**: hand-written TS types + **Zod** (`OpenClawSchema.safeParse`); plugins may add **JSON Schema** for `configSchema`. | **Hybrid + defensive**: shared interfaces; **Zod** at API/config; **`parseObject` / `parseJson`** on unknown JSON; Drizzle **`jsonb`** as loose records. | **OpenClaw** for boundary validation discipline; **Paperclip** for shared-package parity across CLI/UI/server. **Hermes** is weakest for compile-time message contracts. |
| **Mutability** | **`messages` authoritative**, mutated across turns; `api_messages` copies for API/persistence separation; **`IterationBudget`** mutable under lock. | Wide optional `SessionEntry`; **`globalThis`** maps for events/queues—no immutability enforcement. | **Row updates** in PostgreSQL; ephemeral maps (`runningProcesses`, `activeRunExecutions`); **`jsonb` evolves by convention**. | **Hermes** for explicit **ephemeral vs persisted** message copy pattern; **Paperclip** for durable source-of-truth in DB. |
| **Serialization** | `json` / **JSONL** trajectories; **`yaml.safe_load`** merged into `DEFAULT_CONFIG`; **SQLite** sessions with normalization for tool-call shapes. | **JSON5** user config; **atomic JSON** writes (`writeJsonAtomic`); **JSONL** transcripts; tolerant **`readSessionStoreReadOnly`** vs stricter write paths. | JSON-first; **Drizzle `jsonb`** for usage/result/context; log byte caps. | **OpenClaw** for **atomic writes + JSON5** operator UX; **Hermes** for SQLite session normalization patterns. |

### Execution Engine

| Dimension | Hermes Agent | OpenClaw | Paperclip | Best-of-Breed |
|-----------|-------------|----------|-----------|---------------|
| **Async model** | **Hybrid**: async gateways wrap **blocking** `run_conversation`; **`run_in_executor`**; **`_run_async`** bridges async tools with multiple strategies (nested executor, worker-thread loops). | **Native async/await** throughout; embedded pi turn loop. | **async/await**; **`void executeRun(...).catch(...)`** after DB claim for multi-worker safety. | **OpenClaw** for consistent async mental model; **Paperclip** for scheduler/claim idempotency; **Hermes** when you must wrap legacy sync tool code (with eyes open on nested-loop risk). |
| **Topology** | **Linear `while` loop** bounded by `max_iterations`, budgets, interrupts—not DAG/FSM. | **Request → agent run → embedded turn loop**; background **`task-executor`** for lighter workflows. | **Heartbeat FSM**: `queued` → `running` → terminal; **one linear** `setup → adapter.execute → finalize` per invocation. | **Paperclip** for **product-grade run lifecycle**; **Hermes/OpenClaw** for **in-process multi-turn tool loops**. |
| **Events** | **Constructor callbacks**, **`invoke_hook`**, logging—no central bus. | **`emitAgentEvent`** with **`seq` per `runId`**; listener **`Set`**; WebSocket mapping; subscriber **try/catch** isolation. | **Company-scoped `EventEmitter`** for live UI; **DB `appendRunEvent`** timelines; plugin IPC. | **OpenClaw** for **sequenced, run-scoped** application events; **Paperclip** for **dual persisted + live** (with discipline on which is authoritative). |
| **Observability** | Opt-in callbacks; stream-first for health/timeouts/interrupts. | Rich stream taxonomy (`lifecycle`, `tool`, `assistant`, `error`, `compaction`, …); optional OTel-style extensions. | **pino** logs, run events, live SSE-style feed, **`AdapterInvocationMeta`**. | **OpenClaw** for **subscriber-safe, ordered** event streams; **Paperclip** for **DB audit timeline** as forensic spine. |

### Component Model

| Dimension | Hermes Agent | OpenClaw | Paperclip | Best-of-Breed |
|-----------|-------------|----------|-----------|---------------|
| **Abstractions** | **`AIAgent` façade** concentrates policy; **callable + JSON Schema** tools; flat registry. | **`PluginRegistry`**, **`AgentTool`** (pi), factories **`(ctx) => tool`**. | **Agents as DB rows**; **`ServerAdapterModule`** (`execute` + optional hooks); **`definePlugin`**. | **Paperclip** for **thin server / fat adapter** product split; **Hermes** for **fast tool authoring** at cost of god-object pressure. |
| **DI** | Rich **`AIAgent.__init__`** + **globals** (registry, plugin manager) + late imports. | **`CliDeps`**, gateway **`context.deps`**, **`globalThis`** hook/singleton patterns—service-locator flavor. | **Factories** (`heartbeatService(db)`), **`getServerAdapter`** at call time—**no DI container**. | **Paperclip** for explicit **factory + registry** testability; avoid **Hermes/OpenClaw**-style globals for multi-tenant in-process isolation. |
| **Config** | **`DEFAULT_CONFIG`** + **`~/.hermes/config.yaml`** deep merge + env/dotenv—code-first defaults. | **JSON5** + Zod + legacy/secret-ref passes + **`materializeRuntimeConfig`**; **`applyPluginAutoEnable`**. | Zod **instance** config + **DB `adapterConfig`** + workspace policy merge. | **OpenClaw** for operator-friendly **JSON5 + Zod** pipeline; **Paperclip** for **tenant-scoped DB config**. |
| **Extensibility** | **`plugin.yaml` + `register(ctx)`**, pip entry points, `~/.hermes/plugins/`, hooks (`pre_llm_call`, `pre_tool_call`, …), MCP. | **`loadOpenClawPlugins`**, diagnostics, **`plugins.allow/deny/slots`**; **`activate:false` ⇒ `cache:false`** invariant. | **Adapter registry** + external merge + **`builtinFallbacks`**; **JSON-RPC plugins** in **worker processes**; MCP HTTP API for external clients. | **Paperclip** for **process-isolated** extensions; **Hermes** for **low-friction** in-process hooks; **OpenClaw** for **manifest diagnostics** and cache-safe activation rules. |

### Resilience

| Dimension | Hermes Agent | OpenClaw | Paperclip | Best-of-Breed |
|-----------|-------------|----------|-----------|---------------|
| **Error handling** | **`classify_api_error` / `FailoverReason`** → retry vs compress vs rotate credential vs fallback; tool exceptions → **JSON error strings** for the model. | Outer **`runEmbeddedPiAgent`** retry loop; user-visible overflow/rate-limit handling without clobbering good tool text. | **Normalized adapter outcomes**; throws → `failed` + `errorCode: "adapter_failed"`; defensive persistence catches. | **Hermes** for **deep provider taxonomy**; **Paperclip** for **uniform terminal vocabulary** across adapters. |
| **Sandboxing** | **`execute_code`**: subprocess, **stripped env**, UDS/file RPC whitelist—keys not in child. | Optional **Docker**, path bridges, **SSH/remote**—pluggable, setup-dependent. | **Child processes** for adapters; **plugin workers**—trusted-deployment model, not kernel sandbox. | **Hermes** for **narrow code-exec hardening**; **OpenClaw** for **container/remote** deployment options; **Paperclip** for **blast-radius via process boundaries** at scale. |
| **Retry** | **Jittered backoff** on API path; special cases (e.g. `execute_code` iteration refund); mostly **model-driven** tool recovery. | **`MAX_RUN_LOOP_ITERATIONS`** cap on outer loop; **`spawnWithFallback`** errno-based retry—not universal blind retry. | **One automatic retry** on process loss for tracked local adapters; orphan reap; plugin crash backoff. | **OpenClaw** for **bounded outer retries** + targeted spawn retry; **Hermes** for **API-class-aware** backoff. |
| **Recovery** | Context **compression** (multi-pass), checkpoints around destructive ops, **`_persist_session`** on exits/interrupts. | Gateway **draining**, command queue, compaction-on-failure paths, **tool-loop circuit breakers**. | Startup + periodic **orphan reap**, resume queue, **`releaseIssueExecutionAndPromote`**, session compaction hooks. | **Paperclip** for **DB-level orphan and mutex recovery**; **OpenClaw** for **graceful gateway restart** semantics; **Hermes** for **interruptible streaming + session persistence**. |

---

## Cognitive Architecture Comparison

### Control Loop

| Dimension | Hermes Agent | OpenClaw | Paperclip | Best-of-Breed |
|-----------|-------------|----------|-----------|---------------|
| **Pattern** | Canonical **ReAct / tool loop** in harness; no separate planner/reflection graph. | **ReAct inside pi-agent-core**; OpenClaw adds **outer `while (true)`** for compaction/overflow/failover retries. | **No in-repo orchestrator**: each run is **single-shot** `adapter.execute`; loops live in **CLIs/gateways**. | **Hermes/OpenClaw** when the product **is** the agent loop; **Paperclip** when cognition is **delegated** to vetted runtimes. |
| **Step function** | Budget/interrupt → build `api_messages` → stream API → normalize assistant → **tool dispatch** or final text. | Input assembly → **`activeSession.prompt`** → map pi stream to **`emitAgentEvent`** → tool wrapping (`before_tool_call`, loop detection). | **claim → enrich contextSnapshot → adapter.execute → persist**. | **OpenClaw** for **clean separation** of assembly vs embedded stepping; **Hermes** for **all-in-one** control visibility. |
| **Termination** | No tool calls; **max iterations**; budget exhausted (+ optional grace); interrupt; error thresholds near limit. | Run/LLM **idle** timeouts, abort / `sessions_yield`, compaction waits, **tool-loop critical block**, rate-limit rotation caps. | **Process timeout**, provider **max-turns** / `clearSession`, budget gates, concurrency caps, compaction. | **OpenClaw** for **operational** termination breadth; **Paperclip** for **hard run boundaries** suitable for billing/SLAs. |
| **Loop detection** | **Intra-turn** dedupe, delegate caps, read/search anti-spin counters; **no global semantic** loop detection. | Zod-configured detectors (**`genericRepeat`**, **`knownPollNoProgress`**, **`pingPong`**); **`detectToolCallLoop`** can **block** before tool execution. | **Structural** only (mutex, queues)—**no semantic** ping-pong prevention in server. | **OpenClaw** clearly **best** for **harness-level tool-loop breakers**; combine with **Hermes** intra-turn dedupe for dense batches. |

### Memory System

| Dimension | Hermes Agent | OpenClaw | Paperclip | Best-of-Breed |
|-----------|-------------|----------|-----------|---------------|
| **Assembly** | **Layered cached system prompt** + **ephemeral** merge at API time; prefetch/plugin context in **current user message copy**. | **`buildAgentSystemPrompt` / `buildEmbeddedSystemPrompt`** with stable/volatile **cache boundary**; transcript sanitize + **`ContextEngine.assemble`**. | **`contextSnapshot`**, task sessions, **`AdapterSessionCodec`**; prompt sections rendered to **stdin**/HTTP—**not server-owned `messages[]`**. | **Hermes** for **prompt-cache-friendly** ephemeral vs stable split; **OpenClaw** for **engine plug-in** compaction/RAG; **Paperclip** when **adapter owns transcript format**. |
| **Eviction** | **`ContextCompressor`**: prune tool output → protect head/tail → **LLM summarization** (lossy, warned). | Sliding turns, structural drops, **`truncateOversizedToolResultsInSessionManager`**, compaction (SDK + hooks). | Session **rotation + handoff markdown**, wake window, stdout caps; spend budgets gate **invocation** not context window. | **OpenClaw** for **tool-result truncation** before overflow; **Hermes** for **summarization with explicit “do not treat as instructions”** prefix pattern. |
| **Tiers** | Working `messages`/`api_messages`; SQLite/JSON session; persistent MEMORY/USER; **single** external memory provider slot. | In-process working; **session files**; long-term via **memory plugin** restored from cache. | **Persisted** snapshot + **adapter-native** sessions (Claude/Codex) with adapter-managed compaction. | **Paperclip** for **durable multi-run session** in DB + provider native; **Hermes** weakness: **single external memory slot**. |
| **Token management** | Thresholds, preflight compression (up to **3** passes), usage-driven `should_compress`; user pressure warnings. | **`contextTokenBudget`** via context engine; preemptive truncation paths. | **Usage deltas** across runs; rotation thresholds often **adapter-managed**. | **Hermes** for **explicit multi-pass compression** before call; **OpenClaw** for **budget object** in engine API. |

### Tool Interface

| Dimension | Hermes Agent | OpenClaw | Paperclip | Best-of-Breed |
|-----------|-------------|----------|-----------|---------------|
| **Modeling** | **`ToolEntry`** + **`registry.dispatch`**; JSON Schema dicts; async flag + **`_run_async`**. | **`AgentTool`** (pi); **TypeBox** schemas → normalized JSON Schema; Zod for **tool config**, not always params. | **No universal in-process registry** in heartbeat: capabilities = **what the spawned process does**; MCP tools Zod-defined for **external** clients. | **OpenClaw** for **schema + policy pipeline** at scale; **Hermes** for **fastest author-time** ergonomics; **Paperclip** when tools are **CLI policy**, not server dispatch. |
| **Schema** | JSON Schema on registry entries. | TypeBox + **`normalizeToolParameters`** per provider quirks. | Zod on MCP boundary; stdout parsers → **`TranscriptEntry`**. | **OpenClaw** for **normalization layer** across providers. |
| **Registration** | **Import-time** + MCP + **`PluginContext.register_tool`** → **global** registry. | **`createOpenClawCodingTools`**, plugin `registerTool`, MCP bundle materialization. | **Adapter + plugin manifests**; skills via **`listSkills` / `syncSkills`**. | **OpenClaw** + **Paperclip** beat **Hermes** on **isolation** (no global tool singleton in Paperclip core path). |
| **Error feedback** | Exceptions → **`json.dumps({"error": ...})`** or user-visible tool messages—keeps loop alive. | **`pi-tool-definition-adapter`** formatting; blocked loop returns **`blocked: true`**. | Adapter/CLI-defined; MCP parse errors return formatted errors. | **Hermes** pattern for **model-visible JSON errors**; **OpenClaw** for **explicit block** vs silent repeat. |

### Harness-Model Protocol

| Dimension | Hermes Agent | OpenClaw | Paperclip | Best-of-Breed |
|-----------|-------------|----------|-----------|---------------|
| **Wire format** | **`api_mode`**: chat completions (default), **anthropic_messages**, **codex_responses**; role/shape special cases. | Branch on **`model.api`**; Responses/OpenAI/Anthropic/Azure variants; **non-transparent** tool name remaps where needed. | **Per adapter**: stdin+**stream-json** (Claude local), HTTP JSON templates, OpenClaw WS-style frames. | **Hermes/OpenClaw** for **first-class multi-provider shims** in one harness; **Paperclip** when each adapter is a **separate contract** with tests. |
| **Streaming** | **Stream preferred** even without consumers (stale stream, timeouts, interrupt). | **`streamFn`** composition (idle timeout, transcript repair, stop-reason handling, optional Google cache adapter). | Parsed from **adapter stdout**/HTTP streams into transcripts. | **Hermes** + **OpenClaw** both treat streaming as **health + control-plane** concern—not optional sugar. |
| **Providers** | Explicit branches + tool repair (`_repair_tool_call`, fuzzy match), sorted JSON keys for cache stability. | **`registerProviderStreamForModel`**, plugin stream fn override, transport-aware factory. | **Registry** + `processAdapter` fallback for unknown types. | **Hermes/OpenClaw** for **deep provider quirk handling**; **Paperclip** must avoid **`processAdapter` masking misconfig** (see anti-pattern catalog). |
| **Agentic primitives** | Cached/ephemeral system, prefill, reasoning field mapping, synthetic user lines for grace/continuation, interrupt flag. | Embedded pi session + application **`AgentEventStream`** vocabulary decoupled from provider. | **`PAPERCLIP_*` env**, resume/clear, handoff markdown, **`question`** HITL pauses. | **Hermes** for **continuation/recovery primitives** inside one transcript; **Paperclip** for **product HITL** hooks at run boundary. |

### Multi-Agent

| Dimension | Hermes Agent | OpenClaw | Paperclip | Best-of-Breed |
|-----------|-------------|----------|-----------|---------------|
| **Coordination** | **`delegate_task`**: supervisor–worker; parent blocks until children finish; parallel batch via thread pool. | **`sessions_spawn`**, **`spawnSubagentDirect`**, **`registerSubagentRun`**; lanes and session keys; optional ACP. | **Supervisor/board**: assignee agents, **`executionRunId` mutex** per issue, FIFO deferred promotion. | **Paperclip** for **workflow fairness and tenant safety**; **Hermes/OpenClaw** for **LLM subagent trees**. |
| **Handoffs** | Parent sees **delegation + summary only**—not child tool traces. | **`streamTo`** parent for ACP; gateway RPC between tools and core. | **Handoff markdown**, wake payloads, release + promote transactions. | **Paperclip** for **DB-backed handoff** artifacts; **Hermes** for **token-bounded** parent visibility by design. |
| **State sharing** | Isolated child transcripts + **`IterationBudget`**; **MAX_DEPTH = 2**. | Subagent registry + session files; **agent-to-agent** policy lists in config. | **PostgreSQL blackboard** + live events—no shared in-memory cognitive graph. | **Paperclip** when **authoritative state must outlive process**; **OpenClaw** when **embedded session** is king. |

---

## Best-of-Breed Summary Table

| Dimension | Best framework | Why (one line) |
|-----------|----------------|----------------|
| **Message typing discipline** | OpenClaw / Paperclip | Zod/TS at boundaries vs Hermes untyped dict core. |
| **Ephemeral vs persisted messages** | Hermes | Explicit `api_messages` copy pattern protects logs and caches. |
| **Atomic config / session writes** | OpenClaw | `writeJsonAtomic`, JSON5, session append API discipline. |
| **Durable run FSM + multi-worker claims** | Paperclip | PostgreSQL claim pattern, orphan reap, issue mutex. |
| **Structured agent events (forensics)** | OpenClaw | `runId` + monotonic `seq`, isolated subscribers. |
| **DB audit timeline** | Paperclip | `appendRunEvent` + run row as product audit spine. |
| **Provider error taxonomy → actions** | Hermes | classify → backoff → compress → rotate → fallback. |
| **Tool-loop circuit breaking** | OpenClaw | Configurable detectors + `before_tool_call` block path. |
| **In-process tool ergonomics** | Hermes | Callable + schema + import-time registration + hooks. |
| **Extension isolation** | Paperclip | Plugin workers + capability-gated JSON-RPC. |
| **Plugin operator diagnostics** | OpenClaw | Registry diagnostics, allow/deny/slots, manifest provenance. |
| **Sandboxed code execution** | Hermes | Stripped subprocess + RPC whitelist pattern for `execute_code`. |
| **Multi-agent (LLM tree)** | OpenClaw / Hermes | OpenClaw: explicit spawn + policy pipeline; Hermes: depth/cap/blocked-tools guards. |
| **Multi-agent (product/board)** | Paperclip | Issue execution lock + deferred FIFO promotion. |
| **Cognitive loop ownership** | Hermes / OpenClaw | Both own ReAct loops; Paperclip delegates to adapters. |

---

## Recommendations

1. **Pick Hermes-shaped patterns** when you need **maximum provider surface area in one Python process**, **interruptible streaming**, **deep API recovery**, and **cheap tool authoring**—but **budget refactors** to peel policies off `AIAgent`, add **message shape tests**, and **namespace tools** per tenant to offset the global registry.

2. **Pick OpenClaw-shaped patterns** when you are building a **long-lived Node gateway** and need **JSON5 operator config**, **transcript invariants** (single append API + tool-result guard), **ordered agent events**, and **harness-level loop detection**—mitigate **singleton/globalThis** risks with explicit **per-test reset hooks** and document **streamFn composition order**.

3. **Pick Paperclip-shaped patterns** when the product needs **scheduler fairness, billing/budget gates, issue-level mutexes, and cross-surface types**—treat **adapters as the cognitive boundary**, invest in **per-adapter contract tests**, and **never rely on live-only events** for forensics when DB timelines exist.

4. **Synthesize across frameworks**: combine **Hermes**’s ephemeral injection copy discipline with **OpenClaw**’s **seq’d event bus** and **Paperclip**’s **persisted run timeline**; pair **OpenClaw** loop detectors with **Hermes**-style intra-turn dedupe when tools are highly parallel; use **Paperclip**’s claim/orphan patterns for any **multi-worker** agent runner even if the loop is Hermes/OpenClaw inside the adapter process.
