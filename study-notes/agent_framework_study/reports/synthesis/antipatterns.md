# Anti-Pattern Catalog: Hermes Agent, OpenClaw, Paperclip

## Executive Summary

Across Hermes Agent, OpenClaw, and Paperclip, recurring failure modes cluster into five themes: **(1) concentrated orchestration** (god objects and nested policy stacks), **(2) global or process-wide coordination** (registries, `globalThis`, in-memory maps) that fight horizontal scale and test isolation, **(3) schema and transcript drift** (untyped dicts, tolerant reads, open `jsonb`, dual event sources), **(4) fire-and-forget and hybrid-async paths** that obscure completion and ordering, and **(5) security and recovery illusions** (optional sandboxes, silent fallbacks, lossy compression, subagent blind spots). The catalog below names each anti-pattern, ties it to the frameworks where the reports surfaced it, cites evidence from the architectural forensics inputs, and gives concrete remediation.

**Evidence note**: This document cites **components, APIs, and behaviors** named in the phase reports (`hermes-agent.md`, `openclaw.md`, `paperclip.md`). It does not embed repository line numbers.

---

## Critical Anti-Patterns

### Anti-Pattern 1: God-Object Agent Orchestrator

- **Severity**: High  
- **Found In**: **Hermes Agent** (primary); **OpenClaw** (policy + stream composition thickness at shell edge)  
- **Description**: Most agent policy, recovery branches, and loop mechanics concentrate in a small number of modules (`AIAgent`, `run_conversation`, embedded runner + `streamFn` stack), raising coupling, fork cost, and regression risk.  
- **Evidence**: Hermes report: “**`AIAgent` façade** concentrates policy”; “**God-object orchestrator**: most policies live in **`AIAgent` / `run_agent.py`**.” OpenClaw: “**Heavy `streamFn` nesting** makes ‘last writer’ on messages hard to trace.”  
- **Risk**: Hard-to-test behavior matrices; accidental cross-feature regressions; new contributors ship unsafe changes because invariants are implicit.  
- **Remediation**: Extract **stateless policy modules** (compression, provider adapters, tool batch policy) behind narrow interfaces; add **golden transcript tests** per `api_mode`; for OpenClaw, maintain a **`cacheTrace` / stage-ordered diagram** in ops docs and integration tests per provider branch.

### Anti-Pattern 2: Global Tool Registry and Name Collisions

- **Severity**: High  
- **Found In**: **Hermes Agent**  
- **Description**: Tools register into a **process-wide** `ToolRegistry` at import time; collisions warn but do not hard-fail; agent-loop-only tools rely on dispatch guards.  
- **Evidence**: “**Global tool registry**”; “**import-time tool registration**”; “**governance is manual** (registry collisions warn)”; “**multi-tenant** in-process separation” complications.  
- **Risk**: Wrong tool invoked under load or plugin order changes; tests that flake due to import side effects; tenant A’s tool shadowing tenant B’s in hosted scenarios.  
- **Remediation**: **Namespaced registration** (`tenant/plugin/tool`), fail-closed on duplicate **fully-qualified** names in production; per-session **tool allowlists**; lazy registration behind explicit **`bootstrap_tools(session)`** in tests.

### Anti-Pattern 3: Untyped Message Core on the Hot Path

- **Severity**: High  
- **Found In**: **Hermes Agent**  
- **Description**: Core transcripts are **`List[Dict[str, Any]]`** without `TypedDict`/schema validation; provider errors become the backstop for shape drift.  
- **Evidence**: “**Untyped message core**”; “no **`TypedDict`** for messages in the codebase surveyed”; “**runtime** and provider errors as backstop.”  
- **Risk**: Silent field loss/renames; subtle persistence bugs between SQLite and API payloads; refactors that compile but corrupt history.  
- **Remediation**: Introduce **internal message models** (Pydantic or TypedDict) at **serialization boundaries**; **`validate_messages(messages)`** before persistence and after plugin hooks; contract tests per provider for `assistant_message` normalization.

### Anti-Pattern 4: Process-Scoped Singletons and Service Locator Globals

- **Severity**: High  
- **Found In**: **OpenClaw** (primary); **Hermes Agent** (globals + registry)  
- **Description**: Cross-cutting state lives on **`globalThis`**, global registries, or implicit singletons—complicating parallel tests, multi-instance gateways, and hot reload.  
- **Evidence**: OpenClaw: “**Process-scoped singletons** (events, command queue, plugin globals)”; “**globalThis-backed singletons**”; “**service-locator** for cross-cutting plugin state.” Hermes: “**globals** (registry, plugin manager).”  
- **Risk**: Cross-test leakage; undefined behavior when scaling horizontally; “works on my machine” plugin load order bugs.  
- **Remediation**: **Explicit context object** threaded through gateway and plugin activation; **per-run registries** where feasible; test harness **`resetProcessSingletons()`**; document **single-writer** assumptions for queues and event buses.

### Anti-Pattern 5: Fire-and-Forget Dispatch Without Completion Frame

- **Severity**: Medium–High  
- **Found In**: **OpenClaw**; **Paperclip**  
- **Description**: Ingress paths **`void`** dispatch or fire-and-forget run execution; clients must correlate **IDs, dedupe keys, and event streams** rather than a single synchronous RPC result.  
- **Evidence**: OpenClaw: “**Fire-and-forget gateway dispatch** forces clients to rely on **dedupe keys, run IDs, and event streams**.” Paperclip: “**`void executeRun(...).catch(...)`** dispatch after **`claimQueuedRun`**.”  
- **Risk**: Clients lose causality; duplicate submissions; harder incident reconstruction if subscribers miss early events.  
- **Remediation**: Always return **`runId` + accepted timestamp** immediately; enforce **idempotency keys** on client; **buffer first N events** server-side for late subscribers; document **exactly-once UI** patterns.

### Anti-Pattern 6: Tolerant / Fail-Open Reads Hiding Corruption

- **Severity**: High  
- **Found In**: **OpenClaw**; **Paperclip**  
- **Description**: Lenient parsing (`unknown` session rows, `parseObject` non-throws) keeps availability high but lets bad data propagate until a stricter write or provider call explodes.  
- **Evidence**: OpenClaw: “**Tolerant session store parsing** can let **unexpected fields** flow.” Paperclip: “**`parseObject`** … **two strictness levels**”; “**Schema drift** on open **`jsonb`**.”  
- **Risk**: Late-stage failures; silent semantic changes in tool/policy behavior; forensic timelines that disagree with reality.  
- **Remediation**: **Strict mode** for writes + **checksum/version** on `contextSnapshot` / session rows; **alert on parse fallbacks**; periodic **validation job** that re-parses stored JSON with Zod and quarantines bad rows.

### Anti-Pattern 7: Unknown Adapter Fallback Masking Misconfiguration

- **Severity**: Medium–High  
- **Found In**: **Paperclip**  
- **Description**: Unknown adapter types fall through to **`processAdapter`**, which can make misconfiguration look like a “working” path until subtle behavior diverges.  
- **Evidence**: “**Unknown adapter fallback** to `processAdapter` can mask misconfiguration while appearing ‘working.’”  
- **Risk**: Wrong runtime, wrong billing, security policy bypass if generic process path is weaker than dedicated adapter.  
- **Remediation**: **Warn + metrics** on fallback; **feature flag** to fail-closed in staging; **require explicit `adapterType` allowlist** per environment.

---

## Engineering Anti-Patterns

### Anti-Pattern 8: Hybrid Async Bridging Complexity

- **Severity**: Medium  
- **Found In**: **Hermes Agent**  
- **Description**: Async gateways wrap a **sync** loop; **`_run_async`** chooses between nested executors and worker-thread loops for parallel tools—easy to misconfigure under nested event loops.  
- **Evidence**: “**Hybrid async**: `_run_async` multi-strategy bridging is **powerful but easy to get wrong** under load and nested loops.”  
- **Risk**: Deadlocks, thread pool starvation, non-deterministic ordering, flaky parallel tool batches.  
- **Remediation**: Cap **parallelism**; **detect nested loop** and refuse async tools with explicit error in dev; consolidate on **one strategy** per deployment profile.

### Anti-Pattern 9: Raw JSONL Append Bypassing Session Invariants

- **Severity**: High (when practiced)  
- **Found In**: **OpenClaw**  
- **Description**: Tool-result ordering and parent-chain integrity rely on **`SessionManager.appendMessage`**; bypassing it breaks compaction and provider 400s.  
- **Evidence**: “Gateway inject paths insist on **`SessionManager.appendMessage`**; raw JSONL append risks breaking parent chains and compaction summaries”; **`installSessionToolResultGuard`** monkey-patch.  
- **Risk**: Corrupt transcripts; provider errors; irreparable session files.  
- **Remediation**: **File permissions + code search** for direct writes; **CI grep** banning non-API appends; integration tests for tool pair invariants.

### Anti-Pattern 10: Dual Live vs Persisted Event Views

- **Severity**: Medium  
- **Found In**: **Paperclip**  
- **Description**: Live **`EventEmitter`** fanout coexists with DB run events; consumers can pick the wrong source of truth.  
- **Evidence**: “**Dual views** of execution (live vs persisted)—consumers can diverge.”  
- **Risk**: UI shows success while DB shows failure (or vice versa); debugging nightmares under partial failures.  
- **Remediation**: Document **authoritative ordering**: e.g. “**DB run events win**”; reconcile UI from DB on reconnect; emit **reconciliation events** after persistence commits.

### Anti-Pattern 11: Open JSONB as Implicit Schema

- **Severity**: Medium  
- **Found In**: **Paperclip**  
- **Description**: `usageJson`, `resultJson`, `contextSnapshot` evolve by convention without DB-enforced schemas.  
- **Evidence**: “**`jsonb`** … **`contextSnapshot` / `resultJson` evolve by convention**, not DB constraints.”  
- **Remediation**: Versioned DTOs (`contextSnapshotV2`), **database constraints** where possible, **migration scripts** for JSON shape upgrades.

### Anti-Pattern 12: Subagent / Child Registry Desync from Disk

- **Severity**: Medium  
- **Found In**: **OpenClaw**  
- **Description**: In-memory subagent run records may **desync** from session files after crashes.  
- **Evidence**: “**Subagent in-memory registries** may **desync** from disk after crashes—run records must be validated against session files.”  
- **Risk**: Orphan runs, stuck locks, incorrect parent/child relationships in UI.  
- **Remediation**: On startup, **reconcile registry with session store**; persist **child run metadata** in the same atomic write set as parent progress where feasible.

---

## Cognitive Anti-Patterns

### Anti-Pattern 13: No Semantic Loop Detection (Cross-Turn Spin)

- **Severity**: Medium  
- **Found In**: **Hermes Agent**; **Paperclip** (delegated loops)  
- **Description**: Mitigations are intra-turn or structural; models can **burn budget** with near-duplicate actions across turns; Paperclip has **no harness-level semantic ping-pong prevention**.  
- **Evidence**: Hermes: “**Limited semantic loop detection**”; “**no** global semantic loop detection.” Paperclip: “**Loop prevention** is **structural** … **not semantic**.”  
- **Risk**: Runaway cost; repeated destructive operations; user trust loss.  
- **Remediation**: Adopt **OpenClaw-style detectors** at tool boundary; track **tool+args fingerprint** sliding window across turns; hard **spend caps** at scheduler (Paperclip already gates invocation—tie to **per-issue fingerprints**).

### Anti-Pattern 14: Lossy Compression as Hidden Instruction Channel

- **Severity**: Medium  
- **Found In**: **Hermes Agent**  
- **Description**: LLM-based summarization compacts middle history; quality depends on thresholds and summarizer behavior.  
- **Evidence**: “**Lossy compression**”; default compressor “**LLM summarization** of middle with iterative summary updates”; explicit warning prefix so summarized text is not treated as new instructions.  
- **Risk**: Dropped constraints; summarized text interpreted as new goals; subtle safety regressions.  
- **Remediation**: Keep **structured scratchpad** outside summarization; **freeze tool outputs** as append-only artifacts on disk; **never summarize** safety-critical lines; require **human-readable compaction receipts** in logs.

### Anti-Pattern 15: Parent Blind Spot on Delegation Traces

- **Severity**: Medium  
- **Found In**: **Hermes Agent**  
- **Description**: By design, parent sees **delegation + summary** only—not child tool traces—reducing tokens but weakening end-to-end traceability.  
- **Evidence**: “**Parent blind spot on delegation**”; “**debugging/observability gap** for child internals unless instrumented externally.”  
- **Risk**: Incidents where parent decision cannot be explained from persisted logs alone.  
- **Remediation**: Optional **child trace sink** (encrypted, redacted) to object storage; **correlation IDs** across parent/child; sampling-based **full child logs** for internal tenants only.

### Anti-Pattern 16: Mode-Specific Protocol Edge Case Concentration

- **Severity**: Medium  
- **Found In**: **Hermes Agent**; **OpenClaw**  
- **Description**: Provider branches (`api_mode`, `streamFn`, Responses vs chat) concentrate special cases—high regression surface.  
- **Evidence**: Hermes: “**mode-specific edge cases** concentrate complexity in the harness.” OpenClaw: “**streamFn nesting** … ‘last writer’ … hard to trace”; Responses downgrade, Anthropic argument repair, etc.  
- **Risk**: Subtle transcript bugs on one provider only; flaky streaming.  
- **Remediation**: **Provider conformance fixtures**; minimize layers—**pure functions** per stage; visual **diff transcripts** in CI.

### Anti-Pattern 17: Single External Memory Provider Slot

- **Severity**: Low–Medium  
- **Found In**: **Hermes Agent**  
- **Description**: Only **one** external memory provider via `MemoryManager`, limiting multi-backend designs.  
- **Evidence**: “**Single external memory provider slot**.”  
- **Risk**: Vendor lock-in; cannot shard hot vs cold memory.  
- **Remediation**: **Composite MemoryManager** interface with ordered providers; **namespace partitions** per domain.

### Anti-Pattern 18: Opaque Adapter Internals for Forensics

- **Severity**: Medium  
- **Found In**: **Paperclip**  
- **Description**: Reasoning loops live outside the server; cross-provider forensics require **normalizing transcript streams** per adapter.  
- **Evidence**: “**Opaque adapter internals** complicate cross-provider forensics”; tools “**encoded inside provider CLIs**.”  
- **Risk**: Incidents cannot be replayed uniformly; support cannot answer “what did the model see?”  
- **Remediation**: Require adapters to emit **normalized `TranscriptEntry`** streams + **AdapterInvocationMeta** on every run; **contract tests** per adapter for stdout/HTTP parsers.

---

## Cross-Cutting Concerns

### Anti-Pattern 19: Plugin IPC Parse Drops Hiding Worker Corruption

- **Severity**: Medium  
- **Found In**: **Paperclip**  
- **Description**: Plugin JSON-RPC parse errors are **logged and dropped**, favoring uptime over surfacing corruption.  
- **Evidence**: “**Plugin IPC parse drops** … can **hide worker corruption** until logs are read.”  
- **Risk**: Silent partial failures; stale UI; security events missed.  
- **Remediation**: **Metrics + alerts** on parse drop rate; **circuit-break** plugin after threshold; **dead-letter queue** for malformed messages.

### Anti-Pattern 20: Docker / Path Sandbox Misconfiguration as “Soft” Security

- **Severity**: High (operational)  
- **Found In**: **OpenClaw**  
- **Description**: Isolation depends on correct host setup; errors present as tooling failures, not containment upgrades.  
- **Evidence**: “**Docker / path-bridge sandboxing** depends on correct host setup—misconfiguration shows as tooling errors, not automatic containment upgrades.”  
- **Risk**: Agents run with **excessive host access** while operators believe they are sandboxed.  
- **Remediation**: **Startup self-check** (mounts, user namespaces, denylisted paths); **fail closed** if sandbox profile requested but unavailable.

### Anti-Pattern 21: Total Parent + Child Iterations Exceeding Parent Cap

- **Severity**: Medium  
- **Found In**: **Hermes Agent**  
- **Description**: Child agents get **independent `IterationBudget`**; combined work can exceed the parent’s intuitive cap.  
- **Evidence**: “**total parent+children iterations can exceed parent cap**.”  
- **Risk**: Cost surprises; long-running nested work.  
- **Remediation**: Expose **global budget** across tree or **weighted** child budgets; surface **remaining budget** in delegated summaries.

### Anti-Pattern 22: Non-Activating Plugin Cache Divergence

- **Severity**: Medium  
- **Found In**: **OpenClaw**  
- **Description**: Loader rule: **`activate:false` ⇒ `cache:false`**—violating it causes **global command registry divergence**.  
- **Evidence**: Best-practice callout: “non-activating loads must disable cache.”  
- **Risk**: Stale tools/commands after config change; intermittent missing tools.  
- **Remediation**: **Enforce invariant in code** (not docs); **assert** on plugin load path in tests.

### Anti-Pattern 23: CPU-Heavy Adapter Work on Main Event Loop

- **Severity**: Medium  
- **Found In**: **Paperclip**  
- **Description**: Until await boundaries, heavy work can starve co-located workloads.  
- **Evidence**: “**CPU-heavy work** on the main event loop until await boundaries; fairness risk.”  
- **Risk**: Delayed heartbeats, stuck queues, missed timeouts.  
- **Remediation**: **Offload parsing** to worker threads/pools; **yield** after bounded byte reads; **separate process** for hottest adapters (already a direction via child processes—tighten defaults).

---

## Summary Table

| Anti-Pattern | Severity | Hermes | OpenClaw | Paperclip | Category |
|--------------|----------|--------|----------|-----------|----------|
| God-object orchestrator / nested stream stack | High | ✓ | ✓ | — | Engineering / Cognitive shell |
| Global tool registry + weak collision handling | High | ✓ | — | — | Engineering |
| Untyped message core | High | ✓ | — | — | Engineering |
| Process singletons / service locator | High | ✓ | ✓ | partial | Engineering |
| Fire-and-forget dispatch | Med–High | — | ✓ | ✓ | Engineering |
| Tolerant reads / open jsonb drift | High | — | ✓ | ✓ | Engineering |
| Unknown adapter fallback masks config | Med–High | — | — | ✓ | Engineering |
| Hybrid async bridging | Medium | ✓ | — | — | Engineering |
| Bypass SessionManager append | High | — | ✓ | — | Engineering |
| Dual live vs persisted views | Medium | — | — | ✓ | Engineering |
| No semantic loop detection | Medium | ✓ | — | ✓ | Cognitive |
| Lossy LLM compression risks | Medium | ✓ | — | — | Cognitive |
| Parent delegation blind spot | Medium | ✓ | — | — | Cognitive |
| Protocol edge case concentration | Medium | ✓ | ✓ | — | Cognitive |
| Single memory provider slot | Low–Med | ✓ | — | — | Cognitive |
| Opaque adapter internals | Medium | — | — | ✓ | Cognitive |
| Plugin parse drops | Medium | — | — | ✓ | Cross-cutting |
| Sandbox misconfiguration illusion | High (ops) | — | ✓ | — | Cross-cutting |
| Child budgets exceed parent intuition | Medium | ✓ | — | — | Cross-cutting |
| Plugin cache vs activate invariant | Medium | — | ✓ | — | Cross-cutting |
| Event-loop fairness / CPU-heavy adapters | Medium | — | — | ✓ | Cross-cutting |
