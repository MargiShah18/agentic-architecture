# Hermes Agent — Phase 2: Tool Interface Analysis

## Summary

Tools are **plain callables + OpenAI-style JSON Schema dicts** registered in a **process-wide `ToolRegistry` singleton** at import time — **not** a deep class hierarchy or Pydantic-first tool model. **`model_tools.handle_function_call`** is the central dispatcher: coerces args, runs **plugin hooks**, then **`registry.dispatch`**. Some tools are **agent-loop-only** (`todo`, `memory`, `session_search`, `delegate_task`) and must be handled inside `AIAgent` / `HermesAgentLoop`, not via bare dispatch. **Errors** return **JSON strings** with an `"error"` key; **retries** are mostly **model-driven** (invalid JSON injection, empty response retries) plus **API-level** retries, not an automatic tool-retry policy inside `dispatch`.

---

## Detailed analysis

### Tool modeling

- **`ToolEntry`**: slots for `name`, `toolset`, `schema`, `handler`, `check_fn`, `requires_env`, `is_async`, `description`, `emoji`, `max_result_size_chars`.  
- **Handler**: any `Callable`; async supported via `is_async` + `_run_async` bridge.  
- **No mandatory base class** for tools; convention is module-level `registry.register(...)`.  
- **Argument typing**: `coerce_tool_args` in `handle_function_call` aligns stringly-typed model args with schema expectations.

### Schema generation methods

- **Manual / static dicts**: Each `tools/*.py` typically defines a schema dict literal passed to `register`.  
- **Not** primarily Pydantic-generated or introspected from function signatures at runtime.  
- **`registry.get_definitions`**: wraps stored schemas into OpenAI chat format `{"type": "function", "function": {..., "name": ...}}`.

### Built-in tool inventory

- Large **flat namespace** under `tools/` (file, terminal, web, memory, skills, gateway integrations, etc.) discovered through **imports in `model_tools`** (import side effects register tools).  
- **Toolsets** (`toolsets.py`) group names for CLI/config enablement — logical bundles, not separate registries.  
- **MCP**: dynamic tools can register/deregister in response to server notifications (see `registry.deregister` docstring).  
- **Context engines** may add tools via `ContextEngine.get_tool_schemas()` (extension point; default empty).

### Registration and discovery patterns

1. **Import-time registration** in each tool module calling `registry.register`.  
2. **`model_tools`** imports tool modules, runs **MCP discovery**, then **`hermes_cli.plugins.discover_plugins()`** so pip and filesystem plugins register tools and hooks.  
3. **`PluginContext.register_tool`** forwards to the same global `registry.register`.  
4. **Resolution at use**: `dispatch(name, args, **kwargs)` — name is a string key; optional `check_fn` gates availability (env, platform, deps).

### Error feedback loops and retry mechanisms

| Layer | Behavior |
|-------|----------|
| **`registry.dispatch`** | try/except → `{"error": "Tool execution failed: ..."}` JSON string |
| **`handle_function_call`** | Outer try → `{"error": "Error executing {name}: ..."}` |
| **Agent loop** | Invalid tool JSON: up to 3 retries of **same API call**; then inject synthetic **`role: tool`** error messages so the model can self-correct |
| **Unknown tool** | `HermesAgentLoop` returns JSON error listing available tools |
| **Automatic tool retry** | No exponential backoff on tool failures; **execute_code-only** iterations can be **refunded** from `IterationBudget` |

---

## Code references

Registry core (`ToolEntry`, `register`, `get_definitions`, `dispatch`):

```24:166:hermes-agent/tools/registry.py
class ToolEntry:
    """Metadata for a single registered tool."""
    __slots__ = (
        "name", "toolset", "schema", "handler", "check_fn",
        ...
    )
...
    def register(
        self,
        name: str,
        toolset: str,
        schema: dict,
        handler: Callable,
        ...
    ):
        """Register a tool.  Called at module-import time by each tool file."""
...
    def dispatch(self, name: str, args: dict, **kwargs) -> str:
        ...
        except Exception as e:
            ...
            return json.dumps({"error": f"Tool execution failed: {type(e).__name__}: {e}"})
```

Central dispatcher and agent-loop stub guard:

```459:548:hermes-agent/model_tools.py
def handle_function_call(
    function_name: str,
    function_args: Dict[str, Any],
    ...
) -> str:
    ...
    if function_name in _AGENT_LOOP_TOOLS:
        return json.dumps({"error": f"{function_name} must be handled by the agent loop"})
    ...
        result = registry.dispatch(
            function_name, function_args,
            task_id=task_id,
            user_task=user_task,
        )
```

Intra-turn dedupe and delegate cap (model output hygiene):

```3291:3338:hermes-agent/run_agent.py
    def _cap_delegate_task_calls(tool_calls: list) -> list:
        ...
    def _deduplicate_tool_calls(tool_calls: list) -> list:
        """Remove duplicate (tool_name, arguments) pairs within a single turn.
```

Phase 1 plugin bridge (discovery + hooks) remains authoritative (`hermes_cli/plugins.py`, `model_tools` import of `discover_plugins`).

---

## Implications

- **Simplicity**: Minimal abstraction surface — easy to add tools, but **global registry** complicates testing isolation and multi-tenant in-process separation.  
- **Safety**: Agent-loop interception keeps **session-scoped tools** from running without parent context.  
- **Resilience**: Failure modes are **communicated back to the model** as structured JSON errors; recovery quality depends on the **LLM**, not Hermes auto-retrying tools.
