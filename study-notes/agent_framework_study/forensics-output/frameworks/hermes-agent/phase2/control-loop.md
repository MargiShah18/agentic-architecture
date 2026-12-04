# Hermes Agent — Phase 2: Control Loop Extraction

## Summary

Hermes implements a **canonical ReAct-style tool loop**: repeat **LLM(messages + tools) → parse structured tool_calls (if any) → dispatch tools → append results → continue** until the model returns **text without tool calls** (final answer) or a **guardrail** fires. There is **no** explicit Plan-and-Solve planner, **no** Tree-of-Thoughts branching, and **no** dedicated reflection pass; “reflection” appears only as **heuristic continuations** (e.g. Codex intermediate acks, thinking-only prefills) and **retry/recovery** paths inside the same loop. A slimmer **reference loop** lives in `environments/agent_loop.py` for OpenAI-spec servers.

---

## Detailed analysis

### Reasoning pattern

- **Primary**: **ReAct / tool-calling loop** — the architecture doc and `AIAgent.run_conversation` match the classic pattern: tool calls extend history; absence of tool calls ends the turn with `final_response`.
- **Hybrid touches**:  
  - **Forced continuation** when the model emits planning-like intermediate text without tools (Codex path with synthetic user “Continue now…” message).  
  - **Thinking-only recovery** appends assistant state and continues so the next call can emit visible text.  
  These are **control-plane patches**, not a separate reasoning graph.

### Core step function anatomy

Per iteration of the main `while`:

1. **Interrupt / budget gate** — `_interrupt_requested` breaks immediately; `IterationBudget.consume()` or grace handling controls iteration allowance.
2. **Input assembly** — Copy internal `messages` to `api_messages`; inject **memory prefetch** and **plugin `pre_llm_call` context** into the **current turn’s user message** (not persisted); merge **cached system prompt** with **ephemeral system prompt**; optional **prefill messages**; Anthropic cache control; orphan tool-result sanitization; JSON normalization on tool arguments for cache stability.
3. **LLM call** — `_build_api_kwargs` → streaming (preferred) or non-streaming; inner retry loop (up to 3) with compression, fallback, credential rotation, etc.
4. **Output parsing** — Provider-specific normalization to `assistant_message` with `tool_calls`, `content`, `finish_reason`, reasoning fields; validation of JSON arguments; optional fuzzy **tool name repair**.
5. **Action dispatch** — If tool calls: cap `delegate_task`, dedupe identical calls, `_build_assistant_message`, `_execute_tool_calls` (sequential or parallel batch). If none: treat as final text (with multiple edge-case branches for empty content).

### Termination conditions

| Mechanism | Evidence |
|-----------|----------|
| **Step / iteration limit** | `while (api_call_count < self.max_iterations and self.iteration_budget.remaining > 0) or self._budget_grace_call` |
| **Iteration budget** | `IterationBudget` thread-safe counter; separate caps for parent vs subagents (docstring) |
| **Explicit “finish”** | Natural stop: model returns **no** `tool_calls` → `final_response` and `break` |
| **Grace after budget** | When max iterations or budget hit with no answer, inject user plea + `_budget_grace_call` for **one** extra API call |
| **Interrupt** | User interrupt clears loop mid-turn |
| **Token / context** | Not a hard loop exit by token count alone; triggers **compression** and retries rather than always stopping |
| **API retry budget** | `max_retries = 3` per API attempt inside iteration |
| **Error threshold** | Outer `except` on iteration: near `max_iterations - 1` breaks with apology message |

### Loop detection mechanisms

Hermes does **not** implement graph-based loop detection (e.g. repeating state hashes). Mitigations are **local**:

- **`_deduplicate_tool_calls`**: removes duplicate **(tool_name, arguments)** pairs in a **single** assistant turn.
- **`_cap_delegate_task_calls`**: limits parallel `delegate_task` fan-out.
- **Read/search tool tracking** (`model_tools.handle_function_call` notifies file tools) — counters for *consecutive* read patterns (anti-spin), not full loop detection.
- **Invalid JSON retries** capped (e.g. 3) before injecting recovery tool results.
- **Empty content retries** capped before fallback / `(empty)` terminal.

---

## Code references

Main loop guard, interrupt, budget, and message assembly (memory/plugin injection into user message):

```7849:7934:hermes-agent/run_agent.py
        while (api_call_count < self.max_iterations and self.iteration_budget.remaining > 0) or self._budget_grace_call:
            ...
            if self._interrupt_requested:
                interrupted = True
                ...
                break
            ...
            elif not self.iteration_budget.consume():
                _turn_exit_reason = "budget_exhausted"
                ...
                break
            ...
                if idx == current_turn_user_idx and msg.get("role") == "user":
                    _injections = []
                    if _ext_prefetch_cache:
                        _fenced = build_memory_context_block(_ext_prefetch_cache)
```

`IterationBudget` semantics (including subagent note and `execute_code` refund):

```170:211:hermes-agent/run_agent.py
class IterationBudget:
    """Thread-safe iteration counter for an agent.
    ...
    Each subagent gets an independent budget capped at
    ``delegation.max_iterations`` (default 50) — this means total
    iterations across parent + subagents can exceed the parent's cap.
    ...
    ``execute_code`` ... iterations are refunded via :meth:`refund`
```

Tool path vs final text path (continue vs break):

```9667:9821:hermes-agent/run_agent.py
                    assistant_message.tool_calls = self._cap_delegate_task_calls(
                        assistant_message.tool_calls
                    )
                    assistant_message.tool_calls = self._deduplicate_tool_calls(
                        assistant_message.tool_calls
                    )
                    ...
                    self._execute_tool_calls(assistant_message, messages, effective_task_id, api_call_count)
                    ...
                    continue
                
                else:
                    # No tool calls - this is the final response
                    final_response = assistant_message.content or ""
```

Budget grace injection:

```10086:10104:hermes-agent/run_agent.py
        if final_response is None and (
            api_call_count >= self.max_iterations
            or self.iteration_budget.remaining <= 0
        ) and not self._budget_exhausted_injected:
            ...
            self._budget_grace_call = True
            _grace_msg = (
                "Your tool budget ran out. Please give me the information "
```

Reference `HermesAgentLoop` (environment / RL-style): `for turn in range(self.max_turns)` with explicit finish when no tool calls (`environments/agent_loop.py` ~204–512).

---

## Implications

- **Predictability**: Behavior is easy to reason about — standard **single-threaded tool loop** with rich **in-loop recovery** (compression, fallback, retries).
- **Risk**: Without semantic loop detection, pathological models can still **burn budget** on near-duplicate actions across turns (dedupe is **intra-turn** only).
- **Extensibility**: Hooks (`pre_llm_call`, `pre_api_request`, `step_callback`) observe the loop without changing its core shape.
