# Hermes Agent — Phase 1: Data Substrate Analysis

## Summary

Hermes Agent’s **runtime conversation substrate** is deliberately **untyped at the core**: the agent loop, tool I/O, and provider adapters converge on **OpenAI-shaped message dicts** (`role`, `content`, optional `tool_calls`, etc.) and **JSON strings** for tool results. **Structured typing appears at the edges**: `@dataclass` for CLI/gateway/session/plugin manifests, **Pydantic `Field` models** mainly in RL/benchmark environments, and **JSON Schema dicts** for tool parameters in the registry—not as first-class message types. **Serialization** is dominated by `json` and `yaml.safe_load`, with **SQLite** for session rows and **JSONL** for trajectories. **State** is a mutable in-memory `messages` list with selective copying for API-bound payloads and explicit lifecycle hooks for persistence.

---

## Detailed analysis

### Typing strategy

| Layer | Pattern | Role |
|--------|---------|------|
| Core agent loop | `List[Dict[str, Any]]`, plain dicts for API messages | Maximum interoperability with OpenAI-compatible APIs |
| Tool registry | `schema: dict`, handlers typed loosely as `Callable` | Schema is JSON-Schema-shaped dicts, not Pydantic models |
| CLI / gateway / plugins | `@dataclass` (`SessionSource`, `PluginManifest`, etc.) | Stable internal records, cheap construction |
| RL / eval environments | Pydantic `Field(...)` on config-style classes | Validation for experiment configs |

A workspace-wide search for `TypedDict` in `hermes-agent/**/*.py` returned **no matches**, indicating the project does not use `TypedDict` for message shapes.

### Core data primitives and mutability

- **`messages`**: A single list mutated across turns (append assistant/tool/user entries). For API calls, entries are often **`msg.copy()`** so ephemeral injections (memory prefetch, plugin context) do not leak into persisted session data.
- **`IterationBudget`**: Mutable counters behind a **`threading.Lock`** — shared across parent/delegation where configured.
- **`ToolRegistry` / `ToolEntry`**: Registry is a singleton mapping; `ToolEntry` uses `__slots__` for fixed attribute set. Tool **handlers** are plain callables; mutability is in **session stores** (`MemoryManager`, todo store, session DB) passed into `AIAgent`.
- **Tool results**: Conventionally **`str` containing JSON** from `registry.dispatch` / `handle_function_call`, including error payloads `{"error": "..."}`.

### Serialization patterns

- **Tool dispatch errors**: `json.dumps({"error": ...})` from the registry.
- **Trajectory export**: `json.dumps` per JSONL line in `agent/trajectory.py`.
- **Configuration**: `yaml.safe_load` merged into a deep-copied `DEFAULT_CONFIG` in `load_config()`.
- **Session persistence**: SQLite via `_flush_messages_to_session_db` (roles, content, serialized tool call metadata).

### State shape and lifecycle

1. **Turn entry**: `run_conversation` builds or loads history, may run preflight compression, fires `pre_llm_call` plugin hook (ephemeral user-message context only).
2. **Loop**: `while` on `max_iterations`, `iteration_budget`, and optional grace call — each iteration may copy messages into `api_messages`, call the model, then execute tools (sequential or thread-pooled).
3. **Exit / error paths**: `_persist_session` writes JSON log + SQLite when `persist_session` is true, intended to run on interrupts and many failure returns.

---

## Code references

**Message list typing and API-message copying (ephemeral injection, no persistence leak):**

```7914:7934:hermes-agent/run_agent.py
            api_messages = []
            for idx, msg in enumerate(messages):
                api_msg = msg.copy()
                ...
                if idx == current_turn_user_idx and msg.get("role") == "user":
                    _injections = []
                    ...
                    if _injections:
                        _base = api_msg.get("content", "")
                        if isinstance(_base, str):
                            api_msg["content"] = _base + "\n\n" + "\n\n".join(_injections)
```

**Thread-safe iteration budget (mutable shared state):**

```170:211:hermes-agent/run_agent.py
class IterationBudget:
    ...
    def consume(self) -> bool:
        """Try to consume one iteration.  Returns True if allowed."""
        with self._lock:
            if self._used >= self.max_total:
                return False
            self._used += 1
            return True
```

**Tool schemas as dicts + JSON error serialization:**

```149:166:hermes-agent/tools/registry.py
    def dispatch(self, name: str, args: dict, **kwargs) -> str:
        ...
        try:
            if entry.is_async:
                from model_tools import _run_async
                return _run_async(entry.handler(args, **kwargs))
            return entry.handler(args, **kwargs)
        except Exception as e:
            logger.exception("Tool %s dispatch error: %s", name, e)
            return json.dumps({"error": f"Tool execution failed: {type(e).__name__}: {e}"})
```

**Trajectory serialization (JSONL):**

```30:53:hermes-agent/agent/trajectory.py
def save_trajectory(trajectory: List[Dict[str, Any]], model: str,
                    completed: bool, filename: str = None):
    ...
    entry = {
        "conversations": trajectory,
        "timestamp": datetime.now().isoformat(),
        "model": model,
        "completed": completed,
    }
    ...
            f.write(json.dumps(entry, ensure_ascii=False) + "\n")
```

**YAML config merge (typed return `Dict[str, Any]`, file-driven overlay):**

```2249:2273:hermes-agent/hermes_cli/config.py
def load_config() -> Dict[str, Any]:
    """Load configuration from ~/.hermes/config.yaml."""
    import copy
    ensure_hermes_home()
    config_path = get_config_path()
    
    config = copy.deepcopy(DEFAULT_CONFIG)
    
    if config_path.exists():
        try:
            with open(config_path, encoding="utf-8") as f:
                user_config = yaml.safe_load(f) or {}
            ...
            config = _deep_merge(config, user_config)
```

**Session DB flush (normalizing dict vs object tool call shapes):**

```2241:2265:hermes-agent/run_agent.py
            flush_from = max(start_idx, self._last_flushed_db_idx)
            for msg in messages[flush_from:]:
                role = msg.get("role", "unknown")
                content = msg.get("content")
                tool_calls_data = None
                if hasattr(msg, "tool_calls") and msg.tool_calls:
                    tool_calls_data = [
                        {"name": tc.function.name, "arguments": tc.function.arguments}
                        for tc in msg.tool_calls
                    ]
                elif isinstance(msg.get("tool_calls"), list):
                    tool_calls_data = msg["tool_calls"]
                self._session_db.append_message(
                    session_id=self.session_id,
                    role=role,
                    content=content,
                    tool_name=msg.get("tool_name"),
                    tool_calls=tool_calls_data,
                    tool_call_id=msg.get("tool_call_id"),
                    finish_reason=msg.get("finish_reason"),
                    reasoning=msg.get("reasoning") if role == "assistant" else None,
                    reasoning_details=msg.get("reasoning_details") if role == "assistant" else None,
                    codex_reasoning_items=msg.get("codex_reasoning_items") if role == "assistant" else None,
                )
            self._last_flushed_db_idx = len(messages)
```

---

## Implications

1. **Strength**: Dict-shaped messages match provider SDKs directly; fewer translation layers and easier debugging against OpenAI-style logs.
2. **Risk**: Without `TypedDict` or Pydantic for messages, invalid shapes rely on **runtime checks** and provider errors; refactors can miss fields silently.
3. **Hybrid mutability**: Ephemeral `api_msg` copies protect prompt cache and DB, but in-place sanitization paths (e.g. surrogate stripping) **mutate** `messages` intentionally — callers must treat `messages` as authoritative mutable session state.
4. **Operational clarity**: JSON/YAML/SQLite split is predictable for ops (config file, session DB, JSONL exports) but means **no single schema** spans all persistence layers.
