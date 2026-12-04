# Hermes Agent — Phase 2: Multi-Agent Analysis

## Summary

Hermes’ native multi-agent pattern is **hierarchical delegation**: the parent **`AIAgent`** may call **`delegate_task`**, which spawns **child `AIAgent` instances** with **isolated context**, **separate `task_id` / terminal session**, **restricted toolsets**, and **independent `IterationBudget`**. The parent sees only the **delegation tool call and returned summaries** — not child tool traces (**blackboard-style isolation**, not a shared writable blackboard). **Recursion is capped** (`MAX_DEPTH = 2`); **fan-out is capped** (`max_concurrent_children`). There is **no** general peer-to-peer mesh, **market**, or runtime **router agent** beyond the **LLM choosing** to call `delegate_task`.

---

## Detailed analysis

### Coordination model

- **Supervisor / manager–worker**: Parent remains authoritative; children run to completion (batch parallel via `ThreadPoolExecutor` in `delegate_tool.py`; parent blocks until joins).  
- **Pipeline / P2P / market**: **Not** first-class in core — optional higher layers (gateway, cron, plugins) may orchestrate multiple sessions, but the **cognitive loop** is single-agent unless `delegate_task` is used.

### Handoff mechanisms

- **Explicit tool handoff**: Model emits **`delegate_task`** with goals/context; harness runs children.  
- **Router-based**: None internal — routing is **implicit** via LLM tool choice.  
- **Implicit**: Session handoff across HTTP requests is **session DB + stored system prompt**, not agent-to-agent.

### State sharing patterns

- **Blackboard**: **No shared mutable board** between parent and children. Child gets **fresh conversation** and focused system prompt (`_build_child_system_prompt`).  
- **Message passing**: Return value of delegation is **serialized summary JSON/text** appended to parent history as tool output.  
- **Hybrid**: Parent **workspace hints** (`TERMINAL_CWD`, subdirectory hints) passed into child prompt for grounding without copying full parent messages.

### Communication protocol

- **In-process**: Direct Python calls to child `run_conversation` (or equivalent) inside `delegate_task` — not gRPC/HTTP between agents by default.  
- **Cross-session**: Normal user↔agent messaging still applies per child session_id semantics for tools that need it.

### Loop prevention

- **`DELEGATE_BLOCKED_TOOLS`**: children cannot call `delegate_task`, `clarify`, `memory`, `send_message`, `execute_code` — prevents **recursive delegation explosions** and unsafe side channels.  
- **`MAX_DEPTH = 2`**: grandchild delegation rejected.  
- **`_cap_delegate_task_calls`**: limits multiple `delegate_task` calls in **one** parent turn to `delegation.max_concurrent_children`.  
- **Separate iteration budgets**: Subagents do not inherit the parent’s remaining iterations (see `IterationBudget` docstring vs `delegate_tool` passing `iteration_budget=None` for fresh child budget in grep/read context — child gets fresh cap per config).

Evidence of fresh child budget (constructor kwargs in delegate_tool):

```376:376:hermes-agent/tools/delegate_tool.py
        iteration_budget=None,  # fresh budget per subagent
```
(Verify in file context — line from grep; full block read showed comment at 376 in snippet — good.)

### Secondary loop

- **`environments/agent_loop.HermesAgentLoop`**: single agent, not multi-agent — included only to contrast that **RL/benchmark** paths disable `memory` / `session_search` explicitly.

---

## Code references

Delegation model and isolation (module docstring):

```1:17:hermes-agent/tools/delegate_tool.py
"""
Delegate Tool -- Subagent Architecture

Spawns child AIAgent instances with isolated context, restricted toolsets,
and their own terminal sessions. Supports single-task and batch (parallel)
modes. The parent blocks until all children complete.
...
The parent's context only sees the delegation call and the summary result,
never the child's intermediate tool calls or reasoning.
"""
```

Recursion and blocked tools:

```31:53:hermes-agent/tools/delegate_tool.py
DELEGATE_BLOCKED_TOOLS = frozenset([
    "delegate_task",   # no recursive delegation
    "clarify",         # no user interaction
    "memory",          # no writes to shared MEMORY.md
    "send_message",    # no cross-platform side effects
    "execute_code",    # children should reason step-by-step, not write scripts
])
...
MAX_DEPTH = 2  # parent (0) -> child (1) -> grandchild rejected (2)
```

Parent-side delegate call cap:

```3291:3319:hermes-agent/run_agent.py
    def _cap_delegate_task_calls(tool_calls: list) -> list:
        """Truncate excess delegate_task calls to max_concurrent_children.
```

Agent-loop tools must not go through generic dispatch:

```497:498:hermes-agent/model_tools.py
        if function_name in _AGENT_LOOP_TOOLS:
            return json.dumps({"error": f"{function_name} must be handled by the agent loop"})
```

---

## Implications

- **Safety and cost control**: Blocked tools + depth + concurrency caps address **runaway delegation** and **credential/side-effect leakage**.  
- **Observability gap**: Parent **cannot inspect** child reasoning unless the child summary includes it — good for token privacy, weaker for **debugging**.  
- **Scaling**: Parallel children help **embarrassingly parallel subtasks**; there is **no** dynamic load-based orchestrator in-core.
