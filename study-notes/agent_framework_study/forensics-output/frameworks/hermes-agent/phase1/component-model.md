# Hermes Agent — Phase 1: Component Model Analysis

## Summary

Hermes composes behavior through a **large façade class (`AIAgent`)** plus a **registry-based tool system** (`tools/registry.py`). There is **no deep abstract base class hierarchy** for tools; instead, tools are **functions + JSON Schema dicts** registered at import time. **Dependency injection** is **practical constructor injection** (callbacks, `session_db`, `credential_pool`, stores) combined with **global singletons** (tool registry, plugin manager). **Extension** is first-class via **plugins** (`plugin.yaml` + `register(ctx)`), **entry points**, and **hooks**. **Configuration** is **hybrid**: large in-code `DEFAULT_CONFIG` merged with user **`~/.hermes/config.yaml`**, with env expansion — code-first defaults, config-first overrides.

---

## Detailed analysis

### Base class / protocol abstraction depth

- **`AIAgent`**: Central orchestrator (~thousands of lines) — behavior is mostly **methods and flags**, not subclassing of tools.
- **`ToolRegistry` / `ToolEntry`**: Minimal metadata container; handlers are arbitrary callables.
- **Gateway**: `BasePlatformAdapter` pattern exists for messaging platforms (file `gateway/platforms/base.py` per codebase map); ACP uses `acp.Agent` subclassing.
- **Protocols**: Used sparingly compared to concrete classes; the dominant abstraction for tools is **naming + schema**, not `typing.Protocol`.

### Dependency injection patterns

- **Explicit parameters** on `AIAgent.__init__`: model, URLs, toolset filters, **many callbacks**, `session_db`, `iteration_budget`, `fallback_model`, `credential_pool`, checkpoint toggles, `persist_session`, etc.
- **Late imports** inside methods to break cycles (e.g. `handle_function_call` from `model_tools` in `_invoke_tool`).
- **Global registry**: `registry.dispatch` resolves tools by string name — global indirection rather than injected per-agent registries.

### Extension points and plugin system

Discovery order (from `model_tools.py`): import built-in tool modules → optional MCP discovery → **`hermes_cli.plugins.discover_plugins()`**.

Plugins support:

- **`register(ctx)`** with `PluginContext.register_tool` delegating to **`tools.registry.register`**.
- **Hooks** (`VALID_HOOKS`): e.g. `pre_tool_call`, `post_tool_call`, `pre_llm_call`, `post_llm_call`, session lifecycle.
- **Pip plugins** via `importlib.metadata` entry point group `hermes_agent.plugins`, plus filesystem plugins under `~/.hermes/plugins/` and optional project plugins.

### Configuration strategy

- **Code-first**: `DEFAULT_CONFIG` in `hermes_cli/config.py` establishes baseline behavior.
- **Config-first overlay**: `load_config()` deep-merges `yaml.safe_load` from disk.
- **Environment**: `_expand_env_vars` post-processes merged config; `.env` loading occurs at process entry (e.g. `run_agent.py` uses `load_hermes_dotenv`).

Verdict: **hybrid** — shipped defaults + user YAML + env — not a single external-only config model.

---

## Code references

**`AIAgent` constructor surface (callbacks and injected services):**

```516:573:hermes-agent/run_agent.py
    def __init__(
        self,
        base_url: str = None,
        api_key: str = None,
        provider: str = None,
        api_mode: str = None,
        ...
        session_id: str = None,
        tool_progress_callback: callable = None,
        tool_start_callback: callable = None,
        tool_complete_callback: callable = None,
        thinking_callback: callable = None,
        ...
        session_db=None,
        ...
        iteration_budget: "IterationBudget" = None,
        fallback_model: Dict[str, Any] = None,
        credential_pool=None,
        checkpoints_enabled: bool = False,
        ...
        persist_session: bool = True,
    ):
```

**Registry registration API (schema dict + handler):**

```59:91:hermes-agent/tools/registry.py
    def register(
        self,
        name: str,
        toolset: str,
        schema: dict,
        handler: Callable,
        check_fn: Callable = None,
        requires_env: list = None,
        is_async: bool = False,
        ...
    ):
        """Register a tool.  Called at module-import time by each tool file."""
        ...
        self._tools[name] = ToolEntry(
            name=name,
            toolset=toolset,
            schema=schema,
            handler=handler,
            ...
        )
```

**Plugin discovery from `model_tools`:**

```179:184:hermes-agent/model_tools.py
try:
    from hermes_cli.plugins import discover_plugins
    discover_plugins()
except Exception as e:
    logger.debug("Plugin discovery failed: %s", e)
```

**Plugin hooks contract:**

```55:66:hermes-agent/hermes_cli/plugins.py
VALID_HOOKS: Set[str] = {
    "pre_tool_call",
    "post_tool_call",
    "pre_llm_call",
    "post_llm_call",
    "pre_api_request",
    "post_api_request",
    "on_session_start",
    "on_session_end",
    "on_session_finalize",
    "on_session_reset",
}
```

**`PluginContext.register_tool` bridges into global registry:**

```132:158:hermes-agent/hermes_cli/plugins.py
    def register_tool(
        self,
        name: str,
        toolset: str,
        schema: dict,
        handler: Callable,
        ...
    ) -> None:
        """Register a tool in the global registry **and** track it as plugin-provided."""
        from tools.registry import registry

        registry.register(
            name=name,
            toolset=toolset,
            schema=schema,
            handler=handler,
            ...
        )
```

**`load_config` merge strategy:**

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

**Tool path invokes plugin hooks around registry dispatch:**

```496:541:hermes-agent/model_tools.py
        try:
            from hermes_cli.plugins import invoke_hook
            invoke_hook(
                "pre_tool_call",
                tool_name=function_name,
                args=function_args,
                ...
            )
        except Exception:
            pass
        ...
            result = registry.dispatch(
                function_name, function_args,
                task_id=task_id,
                ...
            )
        try:
            from hermes_cli.plugins import invoke_hook
            invoke_hook(
                "post_tool_call",
                tool_name=function_name,
                args=function_args,
                result=result,
                ...
            )
```

---

## Implications

1. **Extension is easy, governance is manual**: Any plugin can register tools/hooks; conflicts are detected as **warnings** on registry name collision, not compile-time errors.
2. **`AIAgent` concentration**: Most policies live in one module — good for shipping velocity, harder for alternative engines that reuse only “parts” without forking.
3. **Testability**: Constructor injection of `session_db` and callbacks supports headless tests; global registry state requires careful test isolation (the repo does use patching in tests).
4. **Config drift risk**: Deep merge of large defaults + YAML means **implicit defaults** may change release-to-release unless users pin or document overrides.
