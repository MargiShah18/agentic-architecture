# Hermes Agent — Architecture Guide

A comprehensive deep-dive into the architecture, design, and internals of Hermes Agent.

---

## Table of Contents

- [What Is Hermes Agent?](#what-is-hermes-agent)
- [High-Level Architecture](#high-level-architecture)
- [The Core: AIAgent and the Conversation Loop](#the-core-aiagent-and-the-conversation-loop)
  - [Initialization](#initialization)
  - [The Conversation Loop](#the-conversation-loop)
  - [Iteration Budget and Grace Calls](#iteration-budget-and-grace-calls)
- [Tool System Architecture](#tool-system-architecture)
  - [The Registry](#the-registry)
  - [Toolsets](#toolsets)
  - [Tool Discovery](#tool-discovery)
  - [Major Tools](#major-tools)
  - [Safety: Approval System](#safety-approval-system)
  - [Background Processes](#background-processes)
- [User Interfaces](#user-interfaces)
  - [CLI](#cli)
  - [Gateway](#gateway)
  - [ACP Adapter (IDE Integration)](#acp-adapter-ide-integration)
  - [Batch Runner](#batch-runner)
- [Supporting Systems](#supporting-systems)
  - [System Prompt Assembly](#system-prompt-assembly)
  - [Context Compression](#context-compression)
  - [Prompt Caching](#prompt-caching)
  - [Memory System](#memory-system)
  - [Session Persistence](#session-persistence)
  - [Cron Scheduler](#cron-scheduler)
  - [Model Resolution](#model-resolution)
  - [Auxiliary LLM Client](#auxiliary-llm-client)
  - [RL Training Environments](#rl-training-environments)
  - [Profiles](#profiles)
- [Data Flow](#data-flow)
- [Key Architectural Decisions](#key-architectural-decisions)
- [File Dependency Chain](#file-dependency-chain)

---

## What Is Hermes Agent?

Hermes Agent is a **fully autonomous AI coding and general-purpose agent** — a system that takes a natural language instruction from a user, reasons about it, and executes a multi-step plan using real tools (shell commands, file editing, web browsing, code execution, browser automation, etc.) in a loop until the task is complete.

It is designed to work across **multiple interfaces**:

| Interface | Description |
|-----------|-------------|
| **Interactive CLI** | Rich terminal UI with spinners, panels, slash commands |
| **Messaging Gateway** | 18 platform adapters (Telegram, Discord, Slack, WhatsApp, Signal, Matrix, and more) |
| **IDE Extensions** | VS Code, Zed, JetBrains via Agent Client Protocol (ACP) |
| **Batch Runner** | Parallel dataset evaluation for benchmarks and RL training |

All interfaces share the same `AIAgent` core — only the input/output layer differs.

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                         User Interfaces                          │
│                                                                  │
│  ┌──────────┐  ┌───────────┐  ┌───────────┐  ┌───────────────┐  │
│  │   CLI    │  │  Gateway   │  │    ACP    │  │ Batch Runner  │  │
│  │ (cli.py) │  │ (gateway/) │  │(acp_adap.)│  │(batch_runner) │  │
│  └────┬─────┘  └─────┬─────┘  └─────┬─────┘  └──────┬────────┘  │
└───────┼──────────────┼──────────────┼───────────────┼────────────┘
        │              │              │               │
        ▼              ▼              ▼               ▼
┌──────────────────────────────────────────────────────────────────┐
│                     AIAgent  (run_agent.py)                       │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                   Conversation Loop                        │  │
│  │                                                            │  │
│  │  while budget.remaining > 0:                               │  │
│  │      response = LLM(messages, tools)                       │  │
│  │      if response.tool_calls:                               │  │
│  │          for call in tool_calls:                            │  │
│  │              result = handle_function_call(call)            │  │
│  │              messages.append(result)                        │  │
│  │      else:                                                 │  │
│  │          return response.content   ← final answer          │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌──────────────┐  ┌────────────────┐  ┌───────────────────┐    │
│  │ Prompt       │  │ Context        │  │ Prompt Caching    │    │
│  │ Builder      │  │ Compressor     │  │ (Anthropic)       │    │
│  └──────────────┘  └────────────────┘  └───────────────────┘    │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                Tool Orchestration  (model_tools.py)               │
│                                                                  │
│  _discover_tools() → get_tool_definitions() →                    │
│  handle_function_call()                                          │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                             ▼
┌──────────────────────────────────────────────────────────────────┐
│                  Tool Registry  (tools/registry.py)               │
│                                                                  │
│  register()  /  dispatch()  /  get_definitions()                 │
└───┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬─────────────┘
    │      │      │      │      │      │      │      │
    ▼      ▼      ▼      ▼      ▼      ▼      ▼      ▼
 Terminal File   Web  Browser Delegate  MCP  Process  Code
  Tool   Tools  Tools  Tool    Tool    Tool  Registry  Exec
```

---

## The Core: AIAgent and the Conversation Loop

### Initialization

`AIAgent.__init__()` in `run_agent.py` wires together every subsystem:

```python
class AIAgent:
    def __init__(self,
        model="anthropic/claude-opus-4.6",
        max_iterations=90,
        enabled_toolsets=None,
        disabled_toolsets=None,
        quiet_mode=False,
        save_trajectories=False,
        platform=None,          # "cli", "telegram", etc.
        session_id=None,
        skip_context_files=False,
        skip_memory=False,
        # ... plus provider, api_mode, callbacks, routing params
    ): ...
```

**What gets set up during initialization:**

| Component | Purpose |
|-----------|---------|
| **Model & API** | LLM model, API mode (`chat_completions`, `anthropic_messages`, `codex_responses`), provider routing, fallback chains |
| **Tool definitions** | `get_tool_definitions()` discovers and filters available tools based on enabled/disabled toolsets |
| **Iteration budget** | Thread-safe `IterationBudget` counter (default 90 per user message) |
| **Memory** | `MemoryManager` with built-in file memory + optional external providers |
| **Compression** | `ContextCompressor` for when conversations exceed context limits |
| **Prompt caching** | Auto-enabled for Claude models via OpenRouter or native Anthropic |
| **Session DB** | SQLite-backed persistence with FTS5 full-text search |
| **Callbacks** | Tool progress, streaming, reasoning, clarification, approval, step callbacks |

### The Conversation Loop

The most important code in the entire codebase lives in `run_conversation()`. Here's the step-by-step flow:

#### 1. Turn Setup

- A **fresh `IterationBudget`** is created for this turn (subagent usage from prior turns doesn't carry over)
- User message is appended to conversation history
- `user_turn_count` is incremented

#### 2. System Prompt

On the first turn, `_build_system_prompt()` assembles the full system prompt and **caches it for the entire session**. It is never rebuilt mid-session to preserve prompt caching. The layers are:

1. Identity (`SOUL.md` or default)
2. Tool guidance blocks
3. Memory blocks (frozen snapshot)
4. Skills manifest
5. Context files (`AGENTS.md`, `.hermes.md`, etc.)
6. Date/time and formatting hints

#### 3. Preflight Compression

If the conversation history is already large, up to 3 compression passes run before entering the main loop.

#### 4. The Main While Loop

```python
while (api_call_count < self.max_iterations
       and self.iteration_budget.remaining > 0) or self._budget_grace_call:
```

Each iteration performs:

1. **Interrupt check** — if the user sent a new message, break out of the loop
2. **Budget consumption** — `consume()` one iteration unit
3. **Build API messages** — create copies of internal messages with transformations:
   - Memory prefetch injected into user message (not system prompt — for cache safety)
   - Reasoning fields mapped to API-specific formats
   - Tool call argument JSON sorted and whitespace-normalized for cache stability
   - `finish_reason`, `_thinking_prefill` stripped from outbound copies
4. **Apply prompt caching** — Anthropic cache control breakpoints on system + last 3 messages
5. **Sanitize** — whitespace and sorted JSON on tool arguments for cache stability
6. **API call** — streaming preferred, with retry logic (up to 3 retries per iteration)
7. **Response handling:**
   - **Tool calls present**: Validate tool names (fuzzy repair for typos), validate JSON args, cap/dedupe delegates, execute via `handle_function_call()`, append results to messages, optionally compress if needed, then **continue** the loop
   - **Text response (no tool calls)**: Strip `<think>` blocks for user-facing output, append final assistant message, **break** out of the loop

#### 5. Grace Path

If the budget runs out without a final answer, a synthetic "please wrap up" user message is injected and `_budget_grace_call` allows **one more** API call without consuming budget.

#### 6. Return Value

```python
{
    "final_response": str,      # The text answer for the user
    "messages": list,           # Full conversation history
    "api_calls": int,           # Number of API calls made
    "completed": bool,          # Whether the agent finished naturally
    # ... token counts, cost data, etc.
}
```

The simple `chat()` method is a convenience wrapper:

```python
def chat(self, message: str) -> str:
    return self.run_conversation(message)["final_response"]
```

### Iteration Budget and Grace Calls

`IterationBudget` is a thread-safe counter:

- **`max_total`**: Maximum iterations (default 90)
- **`consume()`**: Decrements remaining by 1, returns `False` if exhausted
- **`refund()`**: Increments remaining (used for `execute_code`-only iterations, compression restarts)
- **Per-turn reset**: Each `run_conversation()` call creates a fresh budget
- **Subagents**: Get their own separate budget capped by `delegation.max_iterations`

---

## Tool System Architecture

### The Registry

`tools/registry.py` is a **singleton** that serves as the backbone of the entire tool system. Every tool self-registers at module import time:

```python
registry.register(
    name="example_tool",
    toolset="example",
    schema={"name": "example_tool", "description": "...", "parameters": {...}},
    handler=lambda args, **kw: example_tool(args.get("param"), task_id=kw.get("task_id")),
    check_fn=check_requirements,    # optional availability check
    requires_env=["EXAMPLE_API_KEY"],
    is_async=False,
    max_result_size_chars=None,
)
```

Three core operations:

| Operation | Purpose |
|-----------|---------|
| **`get_definitions(tool_names)`** | Returns OpenAI-style tool schemas; runs each tool's `check_fn` to filter out unavailable tools (missing API keys, binaries, etc.) |
| **`dispatch(name, args)`** | Looks up and executes a tool handler; async handlers use `_run_async()` bridge |
| **`check_tool_availability()`** | Returns available vs unavailable toolsets for setup/diagnostics |

Availability checks are cached **per function object** during a single `get_definitions()` call — one check per toolset, not per tool.

All handlers **must return a JSON string**. The registry wraps exceptions into `{"error": "Tool execution failed: ..."}`.

### Toolsets

Tools are grouped into named **toolsets** for bulk enable/disable:

```python
# toolsets.py

_HERMES_CORE_TOOLS = [
    "web_search", "web_extract", "terminal", "read_file", "write_file",
    "patch", "search_files", "browser_navigate", "browser_snapshot", ...,
    "todo", "memory", "session_search", "clarify", "execute_code",
    "delegate_task", "process", "send_message", ...
]

TOOLSETS = {
    "web":      {"tools": ["web_search", "web_extract"], ...},
    "file":     {"tools": ["read_file", "write_file", "patch", "search_files"], ...},
    "browser":  {"tools": ["browser_navigate", ...], "includes": ["web_search"], ...},
    "terminal": {"tools": ["terminal", "process"], ...},
    "safe":     {"tools": [...], ...},  # no terminal, no browser
    "hermes-cli":      {"tools": _HERMES_CORE_TOOLS, ...},
    "hermes-telegram":  {"tools": _HERMES_CORE_TOOLS, ...},
    "hermes-gateway":   {"includes": ["hermes-telegram", "hermes-discord", ...], ...},
    ...
}
```

Key features:
- **Composition**: Toolsets can `include` other toolsets (recursive resolution with cycle/diamond detection)
- **`resolve_toolset(name)`**: Returns the full set of tool names in a toolset
- **`all` / `*`**: Special names that union all toolsets
- **Plugin toolsets**: Toolsets not in `TOOLSETS` resolve dynamically from the registry by toolset name

### Tool Discovery

`model_tools._discover_tools()` imports a fixed list of tool modules (each calls `registry.register()` at import time), then discovers MCP tools and plugin tools.

`get_tool_definitions()` then:

1. Resolves which tools to include based on `enabled_toolsets` / `disabled_toolsets`
2. Filters through `registry.get_definitions()` (availability checks)
3. Post-processes schemas:
   - Dynamic cross-tool references (e.g., `browser_navigate` mentioning `web_search` only if available)
   - `execute_code` schema gets injected list of actually available tools
4. Sets `_last_resolved_tool_names` (process-global, saved/restored around subagent runs)

### Major Tools

#### Terminal (`tools/terminal_tool.py`)

Runs shell commands via pluggable **environments**:

| Environment | Backend |
|-------------|---------|
| `local` | Direct subprocess on host |
| `docker` | Docker container |
| `singularity` | Singularity container |
| `modal` | Modal cloud (direct or managed gateway) |
| `daytona` | Daytona workspace |
| `ssh` | Remote SSH host |

Key features:
- **Per-task isolation**: Each `task_id` gets its own environment instance (`_active_environments[task_id]`)
- **Background processes**: `process_registry.spawn_local` or `spawn_via_env` for long-running commands
- **Sudo handling**: Rewrites `sudo` commands to pipe passwords from env/cache/interactive prompt
- **Idle reaping**: Background cleanup thread terminates inactive environments (respects `process_registry` active processes)
- **Output processing**: ANSI stripping, redaction, exit-code hints for common tools (grep, diff, etc.)

#### File Tools (`tools/file_tools.py`)

- **`read_file`**: Device path blocklist, binary extension blocking, deduplication by mtime (avoids re-sending identical content), character cap, redaction, consecutive-read loop blocking (4+ same reads)
- **`write_file`**: Refuses sensitive system paths (`/etc/`, docker socket), staleness warnings if file changed since last read
- **`patch`**: Apply targeted edits to files
- **`search_files`**: Search file contents and names

All file tools share the same terminal environment via `_get_file_ops(task_id)`.

#### Web Tools (`tools/web_tools.py`)

`web_search` and `web_extract` with multiple backends:

| Backend | Notes |
|---------|-------|
| **Firecrawl** | Direct API or Nous tool gateway |
| **Parallel** | Parallel search provider |
| **Exa** | Exa search API |
| **Tavily** | Tavily search API |

Backend selected via `web.backend` config with automatic fallback. `web_extract` supports PDF and large page summarization via auxiliary LLM.

#### Browser (`tools/browser_tool.py`)

Full browser automation suite:

| Tool | Purpose |
|------|---------|
| `browser_navigate` | Navigate to URL |
| `browser_snapshot` | Accessibility tree snapshot |
| `browser_click` | Click elements |
| `browser_type` | Type into inputs |
| `browser_scroll` | Scroll page |
| `browser_back` | Navigate back |
| `browser_press` | Press keyboard keys |
| `browser_console` | Read console output |
| `browser_vision` | Screenshot analysis |
| `browser_cleanup` | Close browser session |

Drives Chromium via `agent-browser` CLI with optional cloud providers (Browserbase, Browser Use, Firecrawl, Camofox). Includes SSRF protection, URL safety checks, bot-detection heuristics, and accessibility tree snapshots for the model to understand page structure.

#### Delegation (`tools/delegate_tool.py`)

Spawns child `AIAgent` instances for parallel subtask execution:

- **Isolation**: Children get fresh conversations, isolated sandboxes, and intersected toolsets (cannot gain tools the parent lacks)
- **Blocked tools**: No nested `delegate_task`, `clarify`, `memory`, `send_message`, `execute_code` in children
- **Max depth**: 2 (parent → child; no grandchildren)
- **Batch mode**: `ThreadPoolExecutor` with configurable `delegation.max_concurrent_children` (default 3)
- **State safety**: Saves/restores `model_tools._last_resolved_tool_names` around child construction
- **Heartbeat**: Child thread touches parent `_touch_activity` to prevent gateway timeout

#### MCP (`tools/mcp_tool.py`)

Connects to external Model Context Protocol servers:

- **Transports**: stdio (`command` + `args`) or HTTP/Streamable HTTP (`url`)
- **Registration**: Discovered MCP tools get registered into the same `registry` — they appear as native tools
- **Architecture**: Dedicated background asyncio event loop in a daemon thread; long-lived tasks per server; tool calls scheduled with `run_coroutine_threadsafe`
- **Dynamic updates**: Reconnect with backoff; `notifications/tools/list_changed` triggers deregister/re-register
- **Security**: Filtered subprocess environment, redacted credential patterns in errors

#### Code Execution (`tools/code_execution_tool.py`)

Sandboxed code execution — the schema dynamically includes the list of actually available tools so the executed code can call them.

### Safety: Approval System

`tools/approval.py` implements multi-layered protection for dangerous host commands:

```
Command Submitted
       │
       ▼
┌──────────────────┐    ┌──────────────────┐
│ Container env?   │───▶│ Auto-approve     │  (Docker, Singularity, Modal, Daytona)
│ (sandboxed)      │    │                  │
└──────────────────┘    └──────────────────┘
       │ no
       ▼
┌──────────────────┐    ┌──────────────────┐
│ YOLO mode?       │───▶│ Auto-approve     │  (user opted out of approvals)
└──────────────────┘    └──────────────────┘
       │ no
       ▼
┌──────────────────┐
│ Danger detection │
│  • Regex patterns│
│  • Tirith rules  │
└────────┬─────────┘
         │ dangerous
         ▼
┌──────────────────┐    ┌──────────────────┐
│ Smart mode?      │───▶│ Auxiliary LLM    │  (AI evaluates risk)
│                  │    │ approve/deny/    │
│                  │    │ escalate         │
└──────────────────┘    └──────────────────┘
         │ manual
         ▼
┌──────────────────┐
│ User prompt      │    CLI: interactive prompt
│ approve / deny / │    Gateway: /approve or /deny queue
│ always-allow     │
└──────────────────┘
```

Persistent approvals are saved to `command_allowlist` in config.

### Background Processes

`tools/process_registry.py` manages long-running commands:

- **`ProcessSession`**: Unique ID, command, `task_id`, rolling 200KB output buffer, watch patterns with rate limiting
- **Local spawn**: Login shell with optional PTY for interactive CLIs; reader thread appends stdout
- **Sandbox spawn**: `nohup` wrapper with log/PID/exit files; poller loop checks every 2 seconds
- **API**: `poll`, `read_log` (paginated), `wait`, `kill_process`, `write_stdin`, `submit_stdin`, `close_stdin`
- **Completion queue**: Unified queue for completion events and watch-pattern matches
- **Crash recovery**: `processes.json` checkpoint file; `recover_from_checkpoint` re-attaches host PIDs after restart

---

## User Interfaces

### CLI

The interactive terminal experience is built with:

- **Rich** for banners, panels, and formatted output
- **prompt_toolkit** for input with autocomplete and history
- **KawaiiSpinner** (`agent/display.py`) — animated face expressions during API calls
- **Activity feed** — `┊` prefixed lines showing tool progress in real-time
- **Skin engine** (`hermes_cli/skin_engine.py`) — data-driven visual theming

#### Startup Flow

```
hermes_cli/main.py
  └─ _apply_profile_override()   ← sets HERMES_HOME for active profile
  └─ imports
  └─ cli.py: HermesCLI.__init__()
       └─ load_cli_config()      ← merge defaults + user YAML
       └─ init_skin_from_config() ← visual theming
       └─ Resolve model/provider/toolsets
       └─ Construct AIAgent
  └─ HermesCLI.run()
       └─ prompt_toolkit loop    ← interactive input
```

#### Slash Command Registry

All slash commands are defined in a central `COMMAND_REGISTRY` in `hermes_cli/commands.py`:

```python
CommandDef("mycommand", "Description", "Session",
           aliases=("mc",), args_hint="[arg]")
```

**Every downstream consumer derives from this single registry automatically:**

| Consumer | What it generates |
|----------|-------------------|
| CLI dispatch | `process_command()` → `resolve_command()` |
| Gateway dispatch | `GATEWAY_KNOWN_COMMANDS` frozenset |
| CLI help | `COMMANDS_BY_CATEGORY` dict |
| Gateway help | `gateway_help_lines()` |
| Telegram | `telegram_bot_commands()` BotCommand menu |
| Slack | `slack_subcommand_map()` routing |
| Autocomplete | `COMMANDS` flat dict → `SlashCommandCompleter` |

#### Busy Input Mode

When the agent is working, user input behavior is configurable:
- **`interrupt`**: New input breaks the current agent run
- **`queue`**: Input is queued for the next turn

### Gateway

The messaging platform server handles 18+ platforms through a unified architecture:

#### GatewayRunner

```python
class GatewayRunner:
    config: GatewayConfig
    adapters: Dict[Platform, BasePlatformAdapter]
    session_store: SessionStore
    delivery_router: DeliveryRouter
    _running_agents: dict
    _agent_cache: dict  # session_key → (AIAgent, signature)
```

The agent cache is critical: it **reuses `AIAgent` instances** per session key to preserve prompt caching across messages.

#### Message Pipeline

```
Incoming message (from any platform adapter)
       │
       ▼
Authorization (allowlists, pairing for unauthorized DMs)
       │
       ▼
Slash command check (dispatch if matched)
       │
       ▼
Running-agent check (interrupt vs queue, /stop, /status, stale lock eviction)
       │
       ▼
Session resolve/create (SessionStore + build_session_key)
       │
       ▼
Build session context (platform info, connected platforms, PII rules)
       │
       ▼
Agent run (AIAgent.run_conversation)
       │
       ▼
Outbound delivery (adapter.send or DeliveryRouter for cross-platform)
```

#### Platform Adapters

All adapters implement `BasePlatformAdapter` with `connect()`, `disconnect()`, `send()`:

| Platform | Module |
|----------|--------|
| Telegram | `telegram.py` |
| Discord | `discord.py` |
| Slack | `slack.py` |
| WhatsApp | `whatsapp.py` |
| Signal | `signal.py` |
| Matrix | `matrix.py` |
| Mattermost | `mattermost.py` |
| Email | `email.py` |
| SMS | `sms.py` |
| DingTalk | `dingtalk.py` |
| Feishu/Lark | `feishu.py` |
| WeCom | `wecom.py` |
| WeChat | `weixin.py` |
| iMessage (BlueBubbles) | `bluebubbles.py` |
| Home Assistant | `homeassistant.py` |
| Webhook | `webhook.py` |
| HTTP API | `api_server.py` |

### ACP Adapter (IDE Integration)

**Agent Client Protocol (ACP)** enables IDE extensions to drive Hermes as a backend agent:

- Exposes `HermesACPAgent` over **stdio** using JSON-RPC (via the `acp` Python package)
- **ThreadPoolExecutor** bridges the async ACP server with the synchronous `AIAgent`
- Supports MCP server registration from the IDE client
- Logs to **stderr** so stdout stays clean for protocol transport
- Entry point: `python -m acp_adapter` / `hermes acp` / `hermes-acp`

### Batch Runner

Parallel evaluation and dataset processing (`batch_runner.py`):

- Loads JSONL datasets and runs `AIAgent` per item using multiprocessing `Pool`
- Configurable **toolset distributions** (randomize which tools are available per run)
- **Checkpointing and resume** for long-running evaluations
- Aggregates tool usage statistics with stable schemas for Arrow/Parquet/HuggingFace
- CLI via Fire with Rich progress bars

---

## Supporting Systems

### System Prompt Assembly

`agent/prompt_builder.py` + `AIAgent._build_system_prompt()` build the system prompt in layers:

```
┌─────────────────────────────────────────┐
│ Layer 1: Identity                       │
│   SOUL.md or DEFAULT_AGENT_IDENTITY     │
├─────────────────────────────────────────┤
│ Layer 2: Tool Guidance                  │
│   Memory / session_search / skills      │
├─────────────────────────────────────────┤
│ Layer 3: Tool-Use Enforcement           │
│   Model-specific addenda (Gemini, etc.) │
├─────────────────────────────────────────┤
│ Layer 4: Memory Blocks                  │
│   Built-in + external provider content  │
├─────────────────────────────────────────┤
│ Layer 5: Skills Manifest                │
│   Available skill descriptions          │
├─────────────────────────────────────────┤
│ Layer 6: Context Files                  │
│   AGENTS.md, .cursorrules, .hermes.md   │
│   (with injection scanning)             │
├─────────────────────────────────────────┤
│ Layer 7: Date/Time + Formatting         │
│   Current timestamp, formatting hints   │
└─────────────────────────────────────────┘
```

**Critical design rule**: The system prompt is built **once per session** and cached. It is never modified mid-session because that would invalidate Anthropic's prompt cache (which saves substantial API costs). Ephemeral data (memory prefetch, plugin context) goes into user messages instead.

### Context Compression

When conversations exceed context limits, `ContextCompressor` (`agent/context_compressor.py`) compresses the history:

1. **Threshold check**: Estimated tokens exceed `threshold_percent` of model context length
2. **Prune**: Replace old tool result bodies with placeholders (cheap pass)
3. **Protect**: Keep head (system + early turns) and tail by token budget / message counts
4. **Summarize**: Auxiliary LLM summarizes the middle section, with iterative updates via `_previous_summary`
5. **Inject**: Prefixed summary block (`SUMMARY_PREFIX`) replaces compressed messages

Compression can trigger **session splits** — the DB starts a new session linked to the parent, and the system prompt is rebuilt. Compression restarts **refund** one iteration to compensate.

### Prompt Caching

`agent/prompt_caching.py` implements Anthropic-specific cache optimization:

- Applies up to **4 `cache_control` breakpoints**: system prompt + last 3 non-system messages
- Supports TTL of `5m` (default) or `1h`
- Works with both OpenRouter and native Anthropic API modes

Additional cache stability measures throughout the codebase:
- Tool call argument JSON is **sorted and whitespace-normalized**
- Memory/plugin context goes into **user messages**, not the system prompt
- Agent instances are **reused** in the gateway per session key
- System prompt is **frozen** for the session lifetime

### Memory System

Two-layer persistence for cross-session knowledge:

#### Built-in File Memory (`tools/memory_tool.py`)

- **`MEMORY.md`** — environment and project facts
- **`USER.md`** — user preferences and personal details
- Profile-scoped under `HERMES_HOME/memories/`
- Uses `§` delimiter for entries
- **Frozen snapshot** at session start for system prompt; writes persist to disk but do not mutate the cached prompt mid-session
- Content scanned for injection/exfiltration patterns before acceptance

#### Pluggable External Providers (`agent/memory_provider.py`)

- Abstract `MemoryProvider` API for backends like Honcho, Mem0
- **`MemoryManager`** (`agent/memory_manager.py`) orchestrates providers:
  - Merges system prompt blocks from all providers
  - Prefetches recall context (wrapped in `<memory-context>` fences)
  - Syncs turns after each reply
  - Routes memory tool calls to the correct provider
  - Hooks: `on_session_end`, `on_pre_compress`, `on_memory_write`, `on_delegation`
- **Design constraint**: Only one external provider allowed to avoid tool conflicts

### Session Persistence

`SessionDB` (`hermes_state.py`) provides SQLite-backed session storage:

| Feature | Implementation |
|---------|----------------|
| **Storage** | SQLite at `HERMES_HOME/state.db` |
| **Mode** | WAL (Write-Ahead Logging) for concurrent reads |
| **Tables** | `sessions` (metadata, model, costs, title) + `messages` (roles, tool fields, reasoning) |
| **Search** | FTS5 virtual table with triggers on `messages.content` |
| **Schema** | Version 6 with migration support |
| **Concurrency** | Thread-safe writes with `BEGIN IMMEDIATE`, jittered retry on lock contention |
| **Maintenance** | Periodic WAL checkpoint |

The gateway's `SessionStore` adds an in-memory index (`sessions.json`) on top of `SessionDB` for fast session lookup by key.

### Cron Scheduler

`cron/` provides scheduled task execution:

- **`jobs.py`**: Schedule grammar (`parse_schedule`, `parse_duration`, `compute_next_run`), CRUD in `HERMES_HOME/cron/jobs.json`, secure file permissions
- **`scheduler.py`**: `tick()` runs due jobs (called every ~60s from a gateway background thread)
  - File lock prevents double-runs from overlapping processes
  - Each job spins up its own `AIAgent` with session persistence
  - Results delivered to configured platforms via live gateway adapters
  - Supports pre-run scripts under `HERMES_HOME/scripts/`
  - Grace windows for one-shot and catch-up after missed ticks

### Model Resolution

Two complementary systems for knowing what models exist:

#### models.dev Registry (`agent/models_dev.py`)

Fetches and caches the community [models.dev](https://models.dev) registry:
- **Resolution order**: Bundled snapshot (offline) → disk cache → HTTP fetch → in-memory TTL (~1 hour)
- Provides: `ModelInfo`, `ProviderInfo`, `ModelCapabilities`
- Used for provider-aware context lengths and capability detection

#### Model Catalog (`hermes_cli/models.py`)

Canonical static lists per provider + dynamic resolution:
- **Static**: Curated model lists per provider (`_PROVIDER_MODELS`)
- **Dynamic**: OpenRouter live catalog, GitHub model catalog, Anthropic `/v1/models`, custom base URL probing
- Used by: `hermes setup`, `hermes model`, `/model` slash command, gateway model switch

### Auxiliary LLM Client

`agent/auxiliary_client.py` routes non-main LLM work through a unified interface:

**Use cases**: Context compression, session search, web extraction, vision analysis, browser vision, skills hub, MCP sampling, memory flush

**Fallback chain for text**:
```
OpenRouter → Nous Portal → Custom Endpoint → Codex OAuth → Anthropic → Other providers
```

**Fallback chain for vision**:
```
Main provider (if capable) → similar chain with vision support check
```

Includes shims for Codex Responses API and Anthropic Messages API to present a uniform `chat.completions`-like surface. Integrates with credential pools for multi-key providers.

### RL Training Environments

`environments/` bridges Hermes to [Atropos](https://github.com/NousResearch/Atropos) for reinforcement learning:

- **`HermesAgentBaseEnv`**: Extends Atropos `BaseEnv`; configures terminal environments, toolsets, and the agent loop
- **`HermesAgentLoop`**: Same tool loop as production — uses `handle_function_call` from `model_tools`
- **`ToolContext`**: Gives reward functions access to `terminal`, `read_file`, `web_search`, etc., scoped to the rollout's sandbox
- **Two phases**:
  - Phase 1: OpenAI-compatible server with native tool calling
  - Phase 2: ManagedServer + client-side tool call parsers + logprobs for full RL
- **Concrete environments**: `terminal_test_env`, `hermes_swe_env`, `web_research_env`, `terminalbench_2`, `tblite`, `yc_bench`, `agentic_opd_env`

### Profiles

Multi-instance support where each profile gets fully isolated state:

- **Mechanism**: `_apply_profile_override()` in `hermes_cli/main.py` sets `HERMES_HOME` environment variable before any module imports
- **Scope**: All 119+ references to `get_hermes_home()` automatically resolve to the active profile
- **Isolation per profile**: Config, API keys, memory, sessions, skills, gateway state, cron jobs
- **Cross-profile visibility**: Profile operations use `Path.home() / ".hermes" / "profiles"` (anchored to HOME, not HERMES_HOME) so any profile can see all profiles

**Rules for profile-safe code**:
- Use `get_hermes_home()` for all file paths (never hardcode `~/.hermes`)
- Use `display_hermes_home()` for user-facing messages
- Tests must set `HERMES_HOME` env var alongside any `Path.home()` mocks

---

## Data Flow

Here's how a single user message flows through the entire system:

```
User types: "Fix the bug in auth.py"
       │
       ▼
┌─ Interface Layer ─────────────────────────────────────────────┐
│ CLI: prompt_toolkit captures input                            │
│ Gateway: platform adapter emits MessageEvent                  │
│ ACP: JSON-RPC message received on stdio                       │
└───────────────────────────────┬───────────────────────────────┘
                                │
                                ▼
┌─ AIAgent.run_conversation() ──────────────────────────────────┐
│                                                                │
│  1. Create fresh IterationBudget(90)                           │
│  2. Build/reuse cached system prompt                           │
│  3. Append user message to history                             │
│  4. Preflight compression if needed                            │
│                                                                │
│  ┌─ LOOP ────────────────────────────────────────────────────┐ │
│  │                                                            │ │
│  │  Build API messages (inject memory, normalize args)        │ │
│  │  Apply prompt caching breakpoints                          │ │
│  │           │                                                │ │
│  │           ▼                                                │ │
│  │  LLM API Call ──────────────────────────────────────────── │ │
│  │           │                                                │ │
│  │           ▼                                                │ │
│  │  Response: tool_calls = [read_file("auth.py")]             │ │
│  │           │                                                │ │
│  │           ▼                                                │ │
│  │  handle_function_call("read_file", {path: "auth.py"})      │ │
│  │    → registry.dispatch()                                   │ │
│  │    → file_tools.read_file()                                │ │
│  │    → returns file content as JSON                          │ │
│  │           │                                                │ │
│  │  Append tool result to messages, continue loop...          │ │
│  │           │                                                │ │
│  │           ▼                                                │ │
│  │  LLM API Call (now with file content in context)           │ │
│  │           │                                                │ │
│  │           ▼                                                │ │
│  │  Response: tool_calls = [patch("auth.py", ...)]            │ │
│  │    → registry.dispatch()                                   │ │
│  │    → file_tools.patch()                                    │ │
│  │    → returns success                                       │ │
│  │           │                                                │ │
│  │  Append tool result to messages, continue loop...          │ │
│  │           │                                                │ │
│  │           ▼                                                │ │
│  │  LLM API Call (now with patch result in context)           │ │
│  │           │                                                │ │
│  │           ▼                                                │ │
│  │  Response: "I've fixed the bug in auth.py. The issue       │ │
│  │            was a missing null check on line 42..."         │ │
│  │  (No tool calls → final answer → BREAK)                   │ │
│  │                                                            │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                │
│  Return { final_response, messages, api_calls, ... }           │
└───────────────────────────────┬───────────────────────────────┘
                                │
                                ▼
┌─ Interface Layer ─────────────────────────────────────────────┐
│ CLI: Rich panel with response, KawaiiSpinner stops            │
│ Gateway: adapter.send() to platform                           │
│ ACP: JSON-RPC response on stdio                               │
└───────────────────────────────────────────────────────────────┘
```

---

## Key Architectural Decisions

### 1. Synchronous Agent Loop

The core `while` loop in `run_conversation()` is **synchronous**. This simplifies reasoning about state and makes debugging straightforward. Async is only used at the edges: MCP I/O (dedicated background event loop), gateway platform adapters, and the ACP server bridge.

### 2. Registry-Based Tool System

Tools **self-register at import time** — there is no central manifest to maintain. Adding a new tool requires: create the file → import it in `_discover_tools()` → add to a toolset. The registry handles schema collection, dispatch, availability checking, and error wrapping.

### 3. Prompt Caching as a First-Class Concern

The system prompt is **frozen per session**. Memory writes, plugin context, and ephemeral data go into user messages, never the system prompt. Tool argument JSON is sorted and normalized. Agent instances are reused in the gateway. All of this preserves Anthropic's KV cache prefix and saves substantial API costs.

### 4. Environment Isolation

Each `task_id` gets its own terminal environment, file operations context, and browser session. Subagents get completely isolated sandboxes with their own `task_id`. This prevents cross-task interference and enables safe parallel execution.

### 5. Multi-Interface, Single Engine

CLI, gateway (18 platforms), ACP (IDEs), and batch runner all share the same `AIAgent` core. The interface layer only differs in how input arrives and output is delivered. This means bug fixes and improvements benefit all interfaces simultaneously.

### 6. Profile Isolation

Everything under `HERMES_HOME` is profile-scoped. You can run multiple independent Hermes instances with different configs, API keys, memories, sessions, and gateway connections. The `_apply_profile_override()` mechanism sets the environment variable before any imports, so all downstream code automatically scopes to the active profile.

### 7. Graceful Degradation

Tools check availability at startup via `check_fn`. Missing API keys or binaries just disable those tools — the agent works with whatever's available. MCP tools degrade gracefully if the `mcp` package is missing. Web tools fall back through multiple backends. The system is designed to work in partial configurations.

---

## File Dependency Chain

Understanding the import order is critical for making changes:

```
tools/registry.py          ← no deps; imported by all tool files
       ↑
tools/*.py                 ← each calls registry.register() at import time
       ↑
model_tools.py             ← imports tools/registry + triggers tool discovery
       ↑
run_agent.py               ← imports model_tools, builds AIAgent
cli.py                     ← imports run_agent, builds HermesCLI
batch_runner.py            ← imports run_agent for parallel evaluation
environments/              ← imports model_tools for RL training
gateway/run.py             ← imports run_agent for messaging platforms
acp_adapter/server.py      ← imports run_agent for IDE integration
```

The registry sits at the bottom with zero dependencies. Tool files depend only on the registry. Everything else builds upward from there.
