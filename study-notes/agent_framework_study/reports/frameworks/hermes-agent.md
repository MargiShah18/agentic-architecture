# Hermes Agent — Architectural Forensics Report

## Executive Summary

Hermes Agent is a **Python harness** around **OpenAI-shaped chat transcripts** with a **synchronous ReAct-style control loop** inside `AIAgent.run_conversation`. The design optimizes for **provider interoperability** (OpenAI-compatible chat completions as the internal lingua franca, with explicit branches for Anthropic messages and Codex Responses), **operational resilience** (classified API errors, jittered backoff, credential pools, context compression, fallbacks), and **practical extensibility** (import-time tool registration, filesystem/pip plugins, hook points around LLM and tool calls).

The cognitive model is deliberately **classic tool-calling**: LLM → optional parallel function calls → tool results appended to history → repeat until the model answers without tools or a guardrail fires. There is **no** separate planner, reflection graph, or DAG scheduler; “smarts” live in **in-loop heuristics** (dedupe, delegate caps, Codex continuations, thinking-only recovery) and **layered recovery** rather than a second reasoning architecture.

**Key finding:** Hermes trades **type safety and modular decomposition** for **shipping velocity and wire-format fidelity**—a very large façade (`AIAgent`), a **global tool registry**, and **untyped message dicts** keep the stack thin at the cost of test isolation, silent shape drift, and concentrated complexity in `run_agent.py`.

## Architecture Overview

At a high level, **async gateways** (HTTP/ACP) wrap a **blocking agent core**: the gateway schedules `run_conversation` in a thread pool while the loop itself alternates **model calls** and **tool execution** on one logical thread, optionally parallelizing **independent tool calls** via `ThreadPoolExecutor`. **Tools** are **callables + JSON Schema dicts** registered at import time into a process-wide registry; **plugins** add tools and hooks after built-in and MCP discovery.

**State** is an in-memory **`messages` list** (mutable session truth) with **`api_messages` copies** so ephemeral injections (memory prefetch, plugin `pre_llm_call` text) never leak into persisted SQLite/JSON logs. **Memory** splits a **cached, layered system prompt** (identity, tools guidance, persistent MEMORY/USER blocks, external providers, context files) from **per-call recall** injected into the current user turn. **Multi-agent** behavior is **hierarchical delegation** via `delegate_task`: child agents with fresh budgets, restricted toolsets, and isolated transcripts; the parent only sees summaries.

## Engineering Chassis

### Data Substrate

- **Core typing is untyped dicts** (`List[Dict[str, Any]]`) for messages and tool I/O—aligned with OpenAI SDK shapes; **no `TypedDict`** for messages in the codebase surveyed.
- **Structured types at the edges**: `@dataclass` for CLI/gateway/plugin manifests; **Pydantic** mainly in RL/eval configs; tool parameters are **JSON Schema dicts** in `ToolRegistry`, not Pydantic-first models.
- **Serialization**: `json`/`json.dumps` for tool errors and JSONL trajectories; **`yaml.safe_load`** merged into deep-copied `DEFAULT_CONFIG`; **SQLite** for session rows with normalization for both dict- and object-shaped `tool_calls`.
- **Mutability**: `messages` is authoritative and mutated across turns; **`msg.copy()`** for API payloads protects persistence; some sanitization paths intentionally mutate `messages`. **`IterationBudget`** is mutable and **thread-safe** under a lock for parent/delegation scenarios.
- **Implication**: Excellent **debuggability against provider logs**; **weaker compile-time guarantees** and risk of silent refactors missing fields.

### Execution Engine

- **Primary engine**: single-threaded **`while` loop** bounded by `max_iterations`, **`IterationBudget`**, optional **grace call**, and **interrupt** polling—not a DAG or explicit FSM.
- **Concurrency**: **Hybrid**—network layer async with **`run_in_executor`** into sync agent; **`model_tools._run_async`** bridges async tool handlers with multiple strategies (nested executor when a loop is already running, worker-thread loops for parallel tools).
- **Tool batch parallelism**: gated by **`_should_parallelize_tool_batch`** (parseable JSON, blocklisted tools like `clarify`, allowlist/safety heuristics for file tools); otherwise sequential execution.
- **Events**: **Constructor-injected callbacks** (`step_callback`, streaming deltas, tool progress, etc.), **`invoke_hook`** for plugins, and logging—not a central event bus.
- **Implication**: **Predictable ordering** and easier checkpointing; **blocking** the worker thread running the loop; observability is **opt-in** via wiring callbacks.

### Component Model

- **Central façade**: **`AIAgent`** concentrates policy and orchestration (very large module surface) rather than a deep tool class hierarchy.
- **Tools**: **`ToolRegistry` / `ToolEntry`** (`__slots__`) with **string-keyed** dispatch; **no mandatory base class** for tools—**functions + schema** registered at import time.
- **Dependency injection**: rich **`AIAgent.__init__`** (callbacks, `session_db`, `credential_pool`, budgets, persistence flags) plus **globals** (registry, plugin manager) and **late imports** to break cycles.
- **Extension**: **`plugin.yaml` + `register(ctx)`**, pip entry points (`hermes_agent.plugins`), `~/.hermes/plugins/`, hooks (`pre_llm_call`, `pre_tool_call`, `post_tool_call`, session lifecycle, API request hooks).
- **Configuration**: **code-first `DEFAULT_CONFIG`** + **`~/.hermes/config.yaml` deep merge** + env expansion and dotenv—**not** external-only config.
- **Implication**: Fast to extend; **governance is manual** (registry collisions warn); **`AIAgent` concentration** complicates reuse without forking; **config drift** across releases if defaults change.

### Resilience

- **LLM/API path**: **`classify_api_error` / `FailoverReason`** drives retry vs compress vs rotate credential vs fallback; **`jittered_backoff`**; handling for invalid/empty responses, context overflow, long-context tiers, thinking-signature edge cases.
- **Tools**: exceptions typically become **`json.dumps({"error": ...})`** or user-visible tool messages; concurrent workers catch and stringify failures; malformed parallel args **force sequential** execution.
- **`execute_code`**: **subprocess** child with **stripped env**, optional new session, **UDS/file RPC** to parent for allowed tools—keys not passed to child.
- **Other**: optional **checkpoints** before destructive file/terminal ops; **`_persist_session`** on many exits and during interruptible sleeps; **`_SafeWriter`** for stdio robustness.
- **Implication**: **Strong defense in depth** for flaky providers; **high branch complexity** for maintenance and tests; tool errors as strings keep the loop alive but quality of recovery depends on **error specificity** and model behavior.

## Cognitive Architecture

### Control Loop

- **Pattern**: canonical **ReAct / tool loop**—no separate Plan-and-Solve, ToT, or dedicated reflection pass; continuations are **harness patches** (e.g. Codex “Continue now…”, thinking-only recovery).
- **Per iteration**: budget/interrupt gates → build **`api_messages`** (injections, system merge, prefill, cache control, sanitization) → **stream-first API call** with inner retry → normalize **`assistant_message`** → **tool dispatch** or **final text**.
- **Termination**: no tool calls; **max iterations**; **budget exhausted** (with optional **one grace** API call); **interrupt**; **error thresholds** near iteration limit.
- **Loop mitigation**: **intra-turn** `_deduplicate_tool_calls`, **`_cap_delegate_task_calls`**, read/search **anti-spin** counters, capped invalid-JSON handling—**no** global semantic loop detection.
- **Implication**: **Predictable** standard agent behavior; models can still **burn budget** across turns with near-duplicate actions.

### Memory System

- **Stable vs ephemeral**: **Cached system prompt** from ordered layers (identity → tool guidance → gateway system → **persistent** `_memory_store` → **MemoryManager** external block → skills/context files → metadata); **`ephemeral_system_prompt`** merged only at API time.
- **Recall**: **prefetch** and plugin context go into the **current user message copy**—freshness without breaking **prompt-cache-friendly** prefix stability.
- **Compaction**: pluggable **`ContextEngine`**; default **`ContextCompressor`**: prune old tool output → protect head/tail → **LLM summarization** of middle with iterative summary updates—**lossy**, with explicit warning prefix so summarized text is not treated as new instructions.
- **Tiers**: working `messages`/`api_messages`; session SQLite/JSON; persistent MEMORY/USER; optional **single** external memory provider via **`MemoryManager`**; **todo** and inter-tool assistant text act as scratchpad substitutes.
- **Token pressure**: thresholds, preflight compression (up to **3** passes), usage-driven `should_compress`; user-facing **pressure warnings** without changing inputs.

### Tool Interface

- **Model**: **`ToolEntry`** + **`registry.dispatch`**; async tools flagged with **`is_async`** and **`_run_async`**; args coerced in **`handle_function_call`**.
- **Agent-loop-only tools** (`todo`, `memory`, `session_search`, `delegate_task`, …): **blocked** in generic dispatch so they only run with full **`AIAgent`** / **`HermesAgentLoop`** context.
- **Discovery**: imports in **`model_tools`**, MCP notifications, **`discover_plugins()`**; **`PluginContext.register_tool`** → global registry.
- **Errors / retries**: registry and dispatcher return **JSON error strings**; **no** automatic exponential backoff on tool failure except special cases like **`execute_code` iteration refund**; model-driven recovery via **synthetic tool error messages** and API-level retries.
- **Implication**: **Low ceremony** for authors; **global registry** complicates multi-tenant isolation and tests.

### Harness-Model Protocol

- **`api_mode`**: **`chat_completions`** (default OpenAI-compatible), **`anthropic_messages`**, **`codex_responses`** (`instructions` + `input` + converted tools), plus message-shape special cases (e.g. **developer** role for certain models).
- **Tools on wire**: standard OpenAI **parallel function calls**; Responses path uses **`_responses_tools`** conversion; **sorted JSON keys** for cache stability; **`_repair_tool_call`** (including fuzzy match); sanitization for strict APIs.
- **Streaming**: **preferred even without consumers** for stale-stream detection, read timeouts, and interrupt responsiveness.
- **Agentic primitives**: cached system, ephemeral system, **prefill** messages, reasoning fields mapped per provider, **synthetic user** lines for grace/continuation, interrupt flag.
- **Implication**: **One internal transcript** with adapters reduces duplication; **mode-specific edge cases** concentrate complexity in the harness.

### Multi-Agent Coordination

- **Model**: **supervisor–worker** via **`delegate_task`**—parent blocks until children finish; **parallel batch** children use thread pool in `delegate_tool`.
- **Isolation**: children get **fresh `AIAgent`**, **separate `task_id`/terminal**, **child system prompt**; parent history shows **only delegation + summary**—not child tool traces.
- **Guards**: **`MAX_DEPTH = 2`**; **`DELEGATE_BLOCKED_TOOLS`** (no nested `delegate_task`, `clarify`, `memory`, `send_message`, `execute_code` in children); **`_cap_delegate_task_calls`** for per-turn fan-out; **independent child `IterationBudget`** (total parent+children iterations can exceed parent cap).
- **No** first-class peer mesh, market, or in-core router—routing is **the model’s tool choice**.
- **Implication**: **Cost and blast-radius control**; **debugging/observability gap** for child internals unless summaries capture them.

## Strengths

- **Provider-first design**: OpenAI-shaped internals plus first-class Anthropic/Codex branches maximize real-world interoperability.
- **Operational resilience**: layered API recovery (classify → backoff → compress → rotate → fallback), interruptible waits, and broad session persistence.
- **Practical extensibility**: hooks, plugins, MCP, and flat tool registration keep contributor friction low.
- **Context discipline**: separation of cached system vs API-only injections supports **prompt caching** and controlled recall.
- **Delegation controls**: depth, blocked tools, concurrency caps, and isolated child budgets mitigate runaway multi-agent cost and side effects.
- **Sandboxed code execution**: subprocess + stripped env + RPC whitelisting reduces credential exfiltration from generated code.
- **Parallel safe tools**: heuristic parallel execution speeds independent I/O-bound batches without a full task graph.

## Weaknesses & Anti-Patterns

- **God-object orchestrator**: most policies live in **`AIAgent` / `run_agent.py`**, raising coupling and fork/reuse cost.
- **Untyped message core**: no `TypedDict`/schema validation on the hot path—**runtime** and provider errors as backstop.
- **Global tool registry**: complicates **test isolation** and **multi-tenant** in-process separation; name collisions are warnings, not hard errors.
- **Hybrid async**: `_run_async` multi-strategy bridging is **powerful but easy to get wrong** under load and nested loops.
- **Recovery complexity**: overlapping API branches increase **regression risk** and test burden.
- **Limited semantic loop detection**: intra-turn dedupe only; cross-turn spin still possible.
- **Lossy compression**: summarization can drop detail; depends on summary quality and thresholds.
- **Single external memory provider slot**: avoids conflicts but limits multi-backend memory designs.
- **Parent blind spot on delegation**: intentional privacy/token win, weaker **end-to-end traceability** unless instrumented externally.

## Best Practices Worth Adopting

- **Ephemeral vs persisted message copies** for injections (memory/plugins) to protect session stores and caches.
- **Stream-by-default** for long-running model calls to combine **health checks**, timeouts, and **interrupt** handling.
- **Structured API error taxonomy** feeding a small set of recovery actions (compress, rotate, fallback).
- **Tool error as model-visible JSON** to keep the agent loop alive while allowing self-correction.
- **Explicit agent-loop tool boundary** so session-scoped capabilities cannot run without parent context.
- **Delegation sandbox**: depth cap, blocked dangerous tools in children, separate budgets, summarized return channel.
- **Context engine plug-in** with a **cheap-first** compaction pipeline (prune → protect → summarize).
- **Checkpoint hooks** around destructive tools as a user-trust and recoverability layer.

## Key Metrics

| Attribute | Value / pattern |
|-----------|------------------|
| **Language** | Python |
| **LOC estimate** | Not measured in Phase reports; **`run_agent.py`** and **`AIAgent`** are very large concentrated surfaces |
| **Typing strategy** | **Hybrid**: untyped dict messages at core; `@dataclass` / dict configs at edges; Pydantic in RL/eval configs; **no message `TypedDict`** |
| **Async model** | **Hybrid**: async I/O shell; **sync** agent loop; **thread pools** for parallel tools and executor bridging |
| **Control topology** | **Linear ReAct loop** with imperative flags; optional **parallel tool batch**; **not** a DAG/FSM engine |
| **Tool model** | **Callable + JSON Schema dict**; **singleton** `ToolRegistry`; import-time + plugin + MCP registration |
| **Persistence** | **SQLite** sessions, **JSON** session logs, **JSONL** trajectories, **YAML** user config |
| **Multi-agent** | **`delegate_task`** only; **max depth 2**; capped concurrent delegates; **isolated** child transcripts |
| **Primary providers** | OpenAI-compatible **chat completions**, **Anthropic messages**, **Codex Responses** |
