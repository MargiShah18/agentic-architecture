# Hermes Agent vs OpenClaw — Deep Architecture Comparison

> **Author**: Auto-generated analysis from source code inspection  
> **Date**: April 12, 2026  
> **Sources**: Local `hermes-agent/` and `openclaw/` codebases, official docs, ARCHITECTURE.md

---

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Identity & Philosophy](#2-identity--philosophy)
- [3. High-Level Architecture Comparison](#3-high-level-architecture-comparison)
  - [3.1 Hermes Agent Architecture](#31-hermes-agent-architecture)
  - [3.2 OpenClaw Architecture](#32-openclaw-architectur e)
  - [3.3 Architecture Diagram Comparison](#33-architecture-diagram-comparison)
- [4. Workflow Architecture](#4-workflow-architecture)
  - [4.1 Hermes Agent Workflow](#41-hermes-agent-workflow)
  - [4.2 OpenClaw Workflow](#42-openclaw-workflow)
  - [4.3 Workflow Comparison Table](#43-workflow-comparison-table)
- [5. Core Components Deep-Dive](#5-core-components-deep-dive)
  - [5.1 Agent Loop / Runtime](#51-agent-loop--runtime)
  - [5.2 Tool System](#52-tool-system)
  - [5.3 Memory System](#53-memory-system)
  - [5.4 Gateway / Messaging](#54-gateway--messaging)
  - [5.5 Plugin / Extension System](#55-plugin--extension-system)
  - [5.6 Security & Approval](#56-security--approval)
  - [5.7 Session Management](#57-session-management)
- [6. Complete Command Reference](#6-complete-command-reference)
  - [6.1 CLI Commands](#61-cli-commands)
  - [6.2 Slash Commands (In-Chat)](#62-slash-commands-in-chat)
- [7. Key Differences — Side-by-Side](#7-key-differences--side-by-side)
- [8. Strengths & Weaknesses](#8-strengths--weaknesses)
- [9. Brutal Honest Review](#9-brutal-honest-review)
- [10. Who Should Use What?](#10-who-should-use-what)
- [11. Migration Path](#11-migration-path)
- [12. Verdict](#12-verdict)

---

## 1. Executive Summary

| Dimension | Hermes Agent | OpenClaw |
|-----------|-------------|----------|
| **Built by** | Nous Research | Community (originally "Moldbot" → "Clawdbot" → OpenClaw) |
| **Language** | Python | TypeScript / Node.js |
| **License** | MIT | MIT |
| **GitHub Stars** | Growing rapidly (newer) | 100k+ (established) |
| **Core Philosophy** | Modular, composable, research-first autonomous agent | Opinionated, integrated personal assistant appliance |
| **Primary Strength** | Self-improving skills, deep memory, RL training | Multi-channel messaging hub, companion apps |
| **Default Model** | `anthropic/claude-opus-4.6` | Provider-agnostic (GPT-5.4, Claude, Gemini) |
| **Install** | `curl` one-liner + `hermes setup` | `npm install -g openclaw` + `openclaw onboard` |

---

## 2. Identity & Philosophy

### Hermes Agent — "The Self-Improving Agent"

Hermes Agent is a **fully autonomous AI coding and general-purpose agent** from Nous Research. Its defining thesis is the **closed learning loop**: the agent creates skills from experience, improves them during use, nudges itself to persist knowledge, and searches its own past conversations. It's built for people who want an agent that **gets smarter over time** — not just a chatbot but a system that builds institutional knowledge.

Key philosophical pillars:
- **Agent-first, not chat-first** — the conversation loop is just the interface; the real product is autonomous multi-step execution
- **Research-ready** — Atropos RL training environments, batch trajectory generation, trajectory compression for training new tool-calling models
- **Run anywhere, not just your laptop** — six terminal backends (local, Docker, SSH, Daytona, Singularity, Modal) with serverless persistence
- **Single engine, multiple interfaces** — CLI, 18-platform gateway, IDE extensions, batch runner all share one `AIAgent` core

### OpenClaw — "The Personal Assistant Appliance"

OpenClaw is a **personal AI assistant** you run on your own devices. Its thesis is the **multi-channel inbox**: one assistant that answers you on WhatsApp, Telegram, Slack, Discord, iMessage, and 20+ other platforms. The Gateway is the control plane, but the product is the always-on assistant that feels local, fast, and personal.

Key philosophical pillars:
- **Appliance-first** — one process, one config file, batteries included
- **Channel breadth** — 25+ messaging platforms with companion apps on macOS, iOS, Android
- **Plugin-SDK architecture** — massive extensibility through a typed SDK (200+ plugin-sdk subpath exports)
- **Business-grade multi-agent routing** — route inbound channels/accounts/peers to isolated agents

---

## 3. High-Level Architecture Comparison

### 3.1 Hermes Agent Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                      User Interfaces                          │
│                                                               │
│  ┌──────────┐  ┌───────────┐  ┌─────────┐  ┌──────────────┐ │
│  │   CLI    │  │  Gateway   │  │   ACP   │  │ Batch Runner │ │
│  │(Python)  │  │ (18 plats) │  │(IDE ext)│  │  (RL/eval)   │ │
│  └────┬─────┘  └─────┬─────┘  └────┬────┘  └──────┬───────┘ │
└───────┼──────────────┼─────────────┼───────────────┼─────────┘
        │              │             │               │
        ▼              ▼             ▼               ▼
┌──────────────────────────────────────────────────────────────┐
│                  AIAgent (run_agent.py)                        │
│                  ~9,200 lines of core logic                   │
│                                                               │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │              Synchronous Conversation Loop                │ │
│  │  while budget.remaining > 0:                              │ │
│  │      response = LLM(messages, tools)                      │ │
│  │      if tool_calls: execute → append → continue           │ │
│  │      else: return final_answer                            │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                               │
│  ┌────────────┐  ┌────────────┐  ┌──────────────────────┐    │
│  │ Prompt     │  │ Context    │  │ Prompt Caching       │    │
│  │ Builder    │  │ Compressor │  │ (Anthropic 4-point)  │    │
│  └────────────┘  └────────────┘  └──────────────────────┘    │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│              Tool Registry (Singleton)                         │
│              48 tools / 40 toolsets                            │
│              register() → dispatch() → get_definitions()      │
└───┬──────┬──────┬──────┬──────┬──────┬──────┬────────────────┘
    │      │      │      │      │      │      │
    ▼      ▼      ▼      ▼      ▼      ▼      ▼
 Terminal  File   Web  Browser Delegate MCP  Code
 (6 env)  Tools  Tools  (10    Tool   Tool  Exec
           ▼      ▼    tools)  (sub-
        SQLite  FTS5          agents)
```

**Key architectural trait**: The `AIAgent` is a monolithic Python class that owns the conversation loop. Everything is synchronous except MCP I/O and gateway adapters. Tools self-register at import time via a singleton registry.

### 3.2 OpenClaw Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     Client Layer                              │
│                                                               │
│ ┌────────┐ ┌─────────┐ ┌──────────┐ ┌──────┐ ┌───────────┐ │
│ │  CLI   │ │ Control │ │  macOS   │ │ iOS  │ │  Android  │ │
│ │(Node)  │ │   UI    │ │  App     │ │ App  │ │   App     │ │
│ └───┬────┘ └────┬────┘ └────┬─────┘ └──┬───┘ └─────┬─────┘ │
└─────┼───────────┼───────────┼──────────┼───────────┼─────────┘
      │           │           │          │           │
      ▼           ▼           ▼          ▼           ▼
┌──────────────────────────────────────────────────────────────┐
│              Gateway (WebSocket @ :18789)                      │
│              "The Nervous System"                              │
│                                                               │
│  ┌──────────────────┐  ┌──────────────────┐                  │
│  │  Session Store   │  │  Config Runtime  │                  │
│  │  (JSON + memory) │  │  (YAML/JSON)     │                  │
│  └──────────────────┘  └──────────────────┘                  │
│  ┌──────────────────┐  ┌──────────────────┐                  │
│  │  Channel Router  │  │  Plugin Loader   │                  │
│  │  (25+ adapters)  │  │  (Plugin SDK)    │                  │
│  └──────────────────┘  └──────────────────┘                  │
└──────────────────────┬───────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│              Agent Runtime (Pi Agent)                          │
│              Async, event-driven via RPC                       │
│                                                               │
│  ┌────────────┐  ┌────────────┐  ┌──────────────────────┐    │
│  │  Provider  │  │   Tool     │  │  Memory Engine       │    │
│  │  Stream    │  │   Dispatch │  │  (LanceDB + embed)   │    │
│  └────────────┘  └────────────┘  └──────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────────────────┐
│             Channel Adapters (Extensions)                      │
│                                                               │
│  WhatsApp │ Telegram │ Discord │ Slack │ Signal │ iMessage   │
│  Matrix   │ Feishu   │ LINE    │ IRC   │ Nostr  │ MS Teams   │
│  Google Chat │ Mattermost │ WeChat │ Twitch │ Zalo │ + more │
└──────────────────────────────────────────────────────────────┘
```

**Key architectural trait**: Gateway-centric design with a WebSocket control plane. The agent runtime is intentionally separated from the Gateway. Each channel is an extension loaded via a typed Plugin SDK.

### 3.3 Architecture Diagram Comparison

| Aspect | Hermes Agent | OpenClaw |
|--------|-------------|----------|
| **Core pattern** | Monolithic agent class with tool registry | Gateway + Agent Runtime separation |
| **Communication** | Direct function calls (in-process) | WebSocket + RPC (inter-process) |
| **Entry points** | 4 (CLI, Gateway, ACP, Batch Runner) | 6+ (CLI, Control UI, macOS, iOS, Android, Web) |
| **State storage** | SQLite with WAL + FTS5 | JSON files + LanceDB + in-memory index |
| **Config format** | YAML (`~/.hermes/config.yaml`) | YAML/JSON (`openclaw.yaml` / `openclaw.json`) |
| **Home directory** | `~/.hermes/` (profile-scoped) | `~/.openclaw/` |
| **Concurrency model** | Synchronous core, async at edges | Fully async (Node.js event loop) |
| **Plugin model** | Self-registering tools at import time | Plugin SDK with typed subpath exports |

---

## 4. Workflow Architecture

### 4.1 Hermes Agent Workflow

```
User Input
    │
    ▼
┌─────────────────────────────────┐
│ 1. TURN SETUP                   │
│    • Fresh IterationBudget(90)  │
│    • Append user msg to history │
│    • Increment turn count       │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│ 2. SYSTEM PROMPT (first turn)   │
│    Layer 1: Identity (SOUL.md)  │
│    Layer 2: Tool guidance       │
│    Layer 3: Tool enforcement    │
│    Layer 4: Memory blocks       │
│    Layer 5: Skills manifest     │
│    Layer 6: Context files       │
│    Layer 7: Date/formatting     │
│    ⚠ Frozen for entire session  │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│ 3. PREFLIGHT COMPRESSION        │
│    Up to 3 passes if history    │
│    already large                │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────┐
│ 4. MAIN LOOP                                     │
│                                                   │
│  ┌─────────────────────────────────────────────┐ │
│  │ a. Interrupt check (new user message?)      │ │
│  │ b. Consume 1 iteration unit                 │ │
│  │ c. Build API messages:                      │ │
│  │    - Inject memory prefetch                 │ │
│  │    - Map reasoning fields                   │ │
│  │    - Sort/normalize tool args (cache perf)  │ │
│  │ d. Apply prompt caching (4 breakpoints)     │ │
│  │ e. Sanitize whitespace                      │ │
│  │ f. API call (streaming, 3 retries)          │ │
│  │ g. Response handling:                       │ │
│  │    ├─ Tool calls → validate → execute       │ │
│  │    │   → append results → maybe compress    │ │
│  │    │   → CONTINUE loop                      │ │
│  │    └─ Text response → strip <think>         │ │
│  │        → append → BREAK                     │ │
│  └─────────────────────────────────────────────┘ │
└────────────────┬────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│ 5. GRACE PATH                   │
│    If budget exhausted:         │
│    inject "wrap up" message     │
│    allow ONE more API call      │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│ 6. RETURN                       │
│    { final_response,            │
│      messages, api_calls,       │
│      completed, token_counts }  │
└─────────────────────────────────┘
```

### 4.2 OpenClaw Workflow

```
Inbound Message (any channel/client)
    │
    ▼
┌─────────────────────────────────┐
│ 1. CHANNEL ADAPTER              │
│    • Normalize input format     │
│    • Extract sender ID          │
│    • Handle media attachments   │
│    • Voice → transcription      │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│ 2. GATEWAY ROUTING              │
│    • DM pairing / auth check    │
│    • Allowlist verification     │
│    • Session resolution         │
│    • Agent binding (multi-agent)│
│    • Queue mode check           │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│ 3. SLASH COMMAND CHECK          │
│    • If starts with /           │
│    • Directive extraction       │
│    •   (/think, /fast, /model)  │
│    • Dispatch or pass through   │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────┐
│ 4. AGENT RUNTIME (Pi Agent RPC)                  │
│                                                   │
│  ┌─────────────────────────────────────────────┐ │
│  │ a. Provider stream setup                    │ │
│  │ b. Tool calling loop:                       │ │
│  │    reason → act → observe → repeat          │ │
│  │ c. Tool execution with approval gates       │ │
│  │ d. Block streaming to client                │ │
│  │ e. Sub-agent spawning (if needed)           │ │
│  └─────────────────────────────────────────────┘ │
└────────────────┬────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│ 5. REPLY PIPELINE               │
│    • Reply chunking             │
│    • Media generation           │
│    • Platform-specific format   │
│    • Delivery to origin channel │
│    • Cross-platform routing     │
└─────────────────────────────────┘
```

### 4.3 Workflow Comparison Table

| Step | Hermes Agent | OpenClaw |
|------|-------------|----------|
| **Input normalization** | Minimal (CLI captures input directly) | Heavy (25+ channel adapters normalize everything) |
| **Authentication** | Allowlists per platform, DM pairing | DM pairing with approval codes, allowlists |
| **System prompt** | 7-layer, frozen per session | Provider-configured, per-agent |
| **Agent loop** | Synchronous `while` loop with iteration budget | Async event-driven with tool streaming |
| **Iteration limit** | 90 per turn (configurable), grace call | Provider-dependent, no explicit global budget |
| **Compression** | Automatic with LLM summarization (3 passes) | Session-scoped, handled by agent runtime |
| **Tool dispatch** | Singleton registry, self-registering | Plugin SDK, extension-based |
| **Sub-agents** | `delegate_task` tool, max depth 2 | `/subagents` command, spawnable from chat |
| **Output** | Direct text response or tool progress feed | Reply pipeline with chunking, media, cross-platform |
| **Caching** | Anthropic 4-breakpoint KV cache, JSON normalization | Provider-specific caching |

---

## 5. Core Components Deep-Dive

### 5.1 Agent Loop / Runtime

#### Hermes Agent

- **Implementation**: Single `AIAgent` class in `run_agent.py` (~9,200 lines)
- **Loop type**: Synchronous `while` loop
- **Budget**: `IterationBudget` — thread-safe counter, default 90 iterations per turn, with grace call
- **API modes**: 3 (`chat_completions`, `anthropic_messages`, `codex_responses`)
- **Streaming**: Preferred, with 3 retry logic per iteration
- **Subagents**: Fresh `AIAgent` instances via `delegate_task`, max depth 2, max 3 concurrent, intersected toolsets
- **State**: All state lives on the `AIAgent` instance (messages, budget, callbacks, session DB)

#### OpenClaw

- **Implementation**: Pi Agent runtime in RPC mode, separate from Gateway process
- **Loop type**: Async event-driven (Node.js)
- **Budget**: Provider-dependent, no explicit global iteration counter
- **API modes**: Provider stream family abstraction supporting OpenAI, Anthropic, Google, Bedrock, and many more
- **Streaming**: Block streaming and tool streaming via WebSocket
- **Subagents**: First-class `/subagents` command with `list|kill|log|info|send|steer|spawn`
- **State**: Distributed between Gateway (sessions, config) and Agent Runtime (conversation)

### 5.2 Tool System

| Feature | Hermes Agent | OpenClaw |
|---------|-------------|----------|
| **Total tools** | 48 tools in 40 toolsets | Built-in core tools + extension tools |
| **Registration** | Self-registering singleton at import time | Plugin SDK typed contracts |
| **Discovery** | `_discover_tools()` imports tool modules | Plugin loader scans extensions |
| **Schema format** | OpenAI-style JSON schemas | TypeBox/Zod typed schemas |
| **Availability** | `check_fn` per tool (API keys, binaries) | Runtime availability checks |
| **Grouping** | Toolsets with `include` (recursive, cycle-safe) | Plugin categories |
| **Terminal backends** | 6 (local, Docker, SSH, Singularity, Modal, Daytona) | Local exec + containerized |
| **Browser** | 10 browser tools via `agent-browser` CLI | Playwright-based CDP |
| **File ops** | read/write/patch/search with staleness detection | read/write/edit via agent runtime |
| **Web** | 4 backends (Firecrawl, Parallel, Exa, Tavily) | Provider web fetch/search contracts |
| **MCP** | Native support (stdio + HTTP transports) | Native MCP support (`@modelcontextprotocol/sdk`) |
| **Code execution** | Sandboxed with dynamic tool list injection | Via exec tool |

### 5.3 Memory System

| Feature | Hermes Agent | OpenClaw |
|---------|-------------|----------|
| **Architecture** | 3-layer system | LanceDB-powered vector memory |
| **Layer 1** | `MEMORY.md` + `USER.md` (frozen at session start, ~800 + ~500 tokens) | Core memory files |
| **Layer 2** | Episodic skills from experience (auto-created after complex tasks) | Skill-based memory |
| **Layer 3** | SQLite FTS5 conversation index with cross-session LLM summarization | LanceDB embeddings + vector search |
| **Persistence** | File-based (`~/.hermes/memories/`) + SQLite | File-based + LanceDB |
| **External providers** | Pluggable: Honcho, Mem0 | Built-in engine with embedding providers |
| **Injection** | Frozen snapshot in system prompt + prefetch in user messages | Runtime context injection |
| **Cross-session** | FTS5 `session_search` tool + LLM summary | Vector similarity search |
| **User modeling** | `USER.md` with preferences and personal details | User profile in memory engine |
| **Security** | Injection/exfiltration pattern scanning before acceptance | Security runtime checks |

### 5.4 Gateway / Messaging

| Feature | Hermes Agent | OpenClaw |
|---------|-------------|----------|
| **Platform count** | 18 adapters | 25+ adapters |
| **Architecture** | `GatewayRunner` with `BasePlatformAdapter` | WebSocket Gateway with channel extensions |
| **Session reuse** | Agent cache per session key (preserves prompt caching) | Session store with multi-agent routing |
| **Authorization** | Allowlists + DM pairing | DM pairing with approval codes |
| **Cross-platform** | `DeliveryRouter` for cross-platform delivery | Channel routing with reply pipelines |
| **Cron** | Built-in scheduler with platform delivery | Built-in cron with webhook support |
| **Companion apps** | None (CLI + messaging) | macOS, iOS, Android native apps |
| **Control UI** | None (CLI only) | Web-based Control UI (Vite) |
| **Voice** | Voice mode with TTS/STT | Voice Wake + Talk Mode (macOS/iOS/Android) |
| **Canvas** | None | Live Canvas with A2UI |

### 5.5 Plugin / Extension System

#### Hermes Agent

- **Skills**: Markdown-based (`SKILL.md`) with optional scripts
- **Skills Hub**: Community marketplace at agentskills.io
- **Auto-creation**: Agent autonomously creates skills from complex tasks
- **Self-improvement**: Skills evolve during use
- **Plugin tools**: Toolsets resolve dynamically from the registry by name
- **MCP**: Full MCP server integration (stdio + HTTP)

#### OpenClaw

- **Plugin SDK**: Massive typed SDK with 200+ subpath exports
- **Extensions**: Each channel/feature is an extension with `openclaw.plugin.json`
- **ClawHub**: Plugin marketplace
- **Provider plugins**: Typed provider contracts for any LLM
- **Managed plugins**: Bundled, managed, and workspace-level skill layers
- **Plugin isolation**: Extension boundary linting enforced at CI

### 5.6 Security & Approval

#### Hermes Agent

```
Command → Container env? → Auto-approve
                ↓ no
         YOLO mode? → Auto-approve
                ↓ no
         Danger detection (regex + Tirith rules)
                ↓ dangerous
         Smart mode? → Auxiliary LLM evaluate
                ↓ manual
         User prompt (approve / deny / always-allow)
```

- Persistent approvals saved to `command_allowlist`
- Container environments (Docker, Singularity, Modal, Daytona) auto-approve
- YOLO mode for power users
- Smart mode uses auxiliary LLM for risk assessment

#### OpenClaw

- `/approve allow-once|allow-always|deny` for exec approvals
- DM pairing policy per channel (`pairing` / `open`)
- `openclaw pairing approve <channel> <code>` for sender verification
- `openclaw doctor` surfaces risky/misconfigured DM policies
- Group access policies
- SSRF protection policies

### 5.7 Session Management

| Feature | Hermes Agent | OpenClaw |
|---------|-------------|----------|
| **Storage** | SQLite with WAL + FTS5 (schema v6) | JSON store + session runtime |
| **Search** | Full-text search via FTS5 virtual table | Session search via memory engine |
| **Compression** | Prune → protect head/tail → LLM summarize middle → inject | Session-scoped, agent runtime managed |
| **Session splits** | Auto-split on compression, linked to parent | Session reset via commands |
| **Branching** | `/branch` or `/fork` to fork a session | Not available |
| **Background** | `/background` for background sessions | Task management via `/tasks` |
| **Resume** | `/resume [name]` for named sessions | Session continuity via Gateway |
| **Concurrency** | Thread-safe writes with `BEGIN IMMEDIATE` + jittered retry | Async WebSocket-based |
| **Export** | `/save` to file | `/export-session` to HTML |
| **Multi-profile** | Full profile isolation via `HERMES_HOME` env var | Single profile |

---

## 6. Complete Command Reference

### 6.1 CLI Commands

#### Hermes Agent CLI (`hermes`)

| Command | Description |
|---------|-------------|
| `hermes` | Start interactive CLI session |
| `hermes setup` | Run full setup wizard |
| `hermes model` | Choose LLM provider and model |
| `hermes tools` | Configure enabled tools |
| `hermes config set` | Set individual config values |
| `hermes gateway` | Start messaging gateway |
| `hermes gateway setup` | Configure gateway platforms |
| `hermes gateway start` | Start gateway process |
| `hermes update` | Update to latest version |
| `hermes doctor` | Diagnose issues |
| `hermes claw migrate` | Migrate from OpenClaw |
| `hermes claw migrate --dry-run` | Preview migration |
| `hermes claw migrate --preset user-data` | Migrate without secrets |
| `hermes acp` | Start ACP adapter for IDE integration |
| `hermes profile` | Manage profiles |

#### OpenClaw CLI (`openclaw`)

| Command | Description |
|---------|-------------|
| `openclaw` | Default entry point |
| `openclaw onboard` | Interactive onboarding wizard |
| `openclaw onboard --install-daemon` | Onboard + install daemon service |
| `openclaw gateway` | Start Gateway process |
| `openclaw gateway --port 18789` | Start on specific port |
| `openclaw agent` | Run agent in CLI mode |
| `openclaw agent --message "..."` | Send single message |
| `openclaw agent --thinking high` | Set reasoning level |
| `openclaw message send` | Send outbound message |
| `openclaw doctor` | Diagnose configuration |
| `openclaw update` | Update installation |
| `openclaw update --channel stable\|beta\|dev` | Switch release channels |
| `openclaw pairing approve <ch> <code>` | Approve DM pairing |
| `openclaw config` | Manage configuration |
| `openclaw tui` | Terminal UI mode |
| `openclaw qa` | QA lab interface |
| `openclaw proxy` | Proxy management |

### 6.2 Slash Commands (In-Chat)

#### Hermes Agent Slash Commands

**Session Management:**

| Command | Aliases | Description |
|---------|---------|-------------|
| `/new` | `/reset` | Start a new session |
| `/clear` | — | Clear screen + new session |
| `/history` | — | Show conversation history |
| `/save` | — | Save current conversation |
| `/retry` | — | Retry last message |
| `/undo` | — | Remove last exchange |
| `/title` | — | Set session title |
| `/compress` | — | Manually compress context |
| `/rollback` | — | List/restore filesystem checkpoints |
| `/stop` | — | Kill background processes |
| `/queue` | `/q` | Queue prompt for next turn |
| `/resume [name]` | — | Resume named session |
| `/statusbar` | `/sb` | Toggle context/model status bar |
| `/background` | `/bg` | Run in background session |
| `/btw` | — | Ephemeral side question |
| `/plan` | — | Load plan skill |
| `/branch` | `/fork` | Branch/fork current session |

**Configuration:**

| Command | Description |
|---------|-------------|
| `/config` | Show current configuration |
| `/model [name]` | Show/change model |
| `/provider` | Show available providers |
| `/personality` | Set predefined personality |
| `/verbose` | Cycle tool progress display |
| `/reasoning` | Manage reasoning effort |
| `/skin` | Show/change display theme |
| `/voice [on\|off]` | Toggle voice mode |
| `/yolo` | Toggle YOLO (skip approvals) |

**Tools & Skills:**

| Command | Description |
|---------|-------------|
| `/tools [list\|disable\|enable]` | Manage tools |
| `/toolsets` | List available toolsets |
| `/browser [connect\|status]` | Manage Chrome CDP |
| `/skills` | Browse available skills |
| `/<skill-name>` | Run a skill directly |

**Platform:**

| Command | Description |
|---------|-------------|
| `/platforms` | Show connected platforms |
| `/status` | Show current status |
| `/sethome` | Set home platform |
| `/usage` | Show token usage |
| `/insights [--days N]` | Usage insights |

#### OpenClaw Slash Commands

**Core Commands:**

| Command | Aliases | Description |
|---------|---------|-------------|
| `/help` | — | Help information |
| `/commands` | — | List available commands |
| `/status` | — | Current status + provider usage |
| `/whoami` | `/id` | Show sender ID |
| `/tools [compact\|verbose]` | — | Show agent capabilities |
| `/skill [input]` | — | Run specific skill |
| `/tasks` | — | List active/recent tasks |
| `/context [list\|detail]` | — | Explain current context |
| `/export-session` | `/export` | Export session to HTML |
| `/allowlist` | — | Manage allowlist |
| `/approve` | — | Handle exec approvals |
| `/btw [question]` | — | Side question (no context impact) |
| `/session idle [time]` | — | Auto-unfocus management |
| `/session max-age [time]` | — | Hard max-age management |
| `/subagents` | — | Control sub-agent runs |
| `/acp [options]` | — | ACP runtime sessions |
| `/agents` | — | List bound agents |
| `/focus` | — | Bind thread to agent |

**Directives (stripped before model):**

| Directive | Description |
|-----------|-------------|
| `/think` | Enable/control reasoning |
| `/fast` | Use faster model |
| `/verbose` | Verbose output |
| `/trace` | Debug tracing |
| `/reasoning` | Reasoning level |
| `/elevated` | Elevated permissions |
| `/exec` | Direct execution |
| `/model` | Model override |
| `/queue` | Queue mode |

**Management (if enabled):**

| Command | Description |
|---------|-------------|
| `/config` | Configuration management |
| `/mcp` | MCP server management |
| `/plugins` | Plugin management |
| `/debug` | Debug tools |
| `!` or `/bash` | Host shell commands |

---

## 7. Key Differences — Side-by-Side

| Dimension | Hermes Agent | OpenClaw |
|-----------|-------------|----------|
| **Language** | Python (monorepo) | TypeScript/Node.js (monorepo) |
| **Install method** | `curl` + bash script | `npm install -g` |
| **Setup time** | ~5-10 min (wizard + env config) | ~3-5 min (onboard wizard) |
| **Runtime** | Python process | Node.js process |
| **Agent core** | Single `AIAgent` class (~9.2k LOC) | Pi Agent runtime (RPC) |
| **Conversation loop** | Synchronous `while` loop | Async event-driven |
| **Iteration budget** | Explicit (90/turn, thread-safe) | Provider-dependent |
| **System prompt** | 7-layer, frozen per session | Provider-configured |
| **Prompt caching** | First-class (Anthropic 4-breakpoint) | Provider-dependent |
| **Tool count** | 48 tools / 40 toolsets | Core built-in + extension tools |
| **Tool registration** | Self-registering at import | Plugin SDK contracts |
| **Terminal backends** | 6 (local, Docker, SSH, Singularity, Modal, Daytona) | Local + containerized |
| **Browser tools** | 10 tools via agent-browser | Playwright CDP |
| **Memory layers** | 3 (files, skills, FTS5) | LanceDB vector + files |
| **Messaging platforms** | 18 | 25+ |
| **Companion apps** | None | macOS, iOS, Android |
| **Control UI** | None | Web-based (Vite) |
| **Canvas** | None | Live Canvas + A2UI |
| **Voice** | TTS/STT mode | Voice Wake + Talk Mode |
| **Session branching** | Yes (`/branch`, `/fork`) | No |
| **Session search** | FTS5 + LLM summarization | Vector similarity |
| **RL training** | Built-in (Atropos environments) | Not available |
| **Batch evaluation** | Built-in (JSONL datasets) | Not available |
| **Skill auto-creation** | Yes (from experience) | No (manual/marketplace) |
| **Skill self-improvement** | Yes (during use) | No |
| **Profile isolation** | Full multi-profile | Single profile |
| **Subagent depth** | Max 2 (parent → child) | Configurable |
| **Cron scheduler** | Built-in with platform delivery | Built-in with webhooks |
| **Default model** | Claude Opus 4.6 (via OpenRouter) | Provider-agnostic |
| **Model sources** | OpenRouter (200+), Nous Portal, custom | Direct providers + OAuth subscriptions |
| **IDE integration** | ACP (VS Code, Zed, JetBrains) | ACP + native binding |
| **Telemetry** | Zero | Minimal/opt-in |
| **Package manager** | pip/uv | pnpm/npm/bun |
| **CI/Lint tooling** | pytest | oxlint, tsgo, vitest, jscpd |
| **Codebase size** | Medium (~focused Python) | Large (~1500 scripts in package.json) |
| **Plugin SDK exports** | N/A (self-registering) | 200+ typed subpath exports |

---

## 8. Strengths & Weaknesses

### Hermes Agent

**Strengths:**
1. **Self-improving intelligence** — The closed learning loop (auto-skill creation + self-improvement + memory nudges) is genuinely unique. No other open-source agent does this
2. **Prompt caching excellence** — System prompt frozen per session, JSON arg normalization, agent reuse — this saves real money at scale
3. **Research infrastructure** — Atropos RL environments and batch runner make it production-ready for ML research teams
4. **Terminal backend variety** — 6 backends including serverless (Modal, Daytona) means your agent's environment survives across sessions
5. **Session branching** — Ability to fork conversations is powerful for exploration workflows
6. **Explicit iteration budgets** — Thread-safe, refundable, with grace calls — prevents runaway costs
7. **Zero telemetry** — Truly private
8. **Clean architecture** — The registry pattern with self-registering tools is elegant and maintainable

**Weaknesses:**
1. **No companion apps** — No macOS/iOS/Android native clients
2. **No visual UI** — No Control UI, no Canvas, no web dashboard
3. **Fewer messaging platforms** — 18 vs 25+ (missing LINE, Nostr, Twitch, Zalo, Google Chat, Synology, Nextcloud Talk)
4. **Python-only** — Slower startup, heavier memory, more complex deployment than Node.js
5. **Monolithic AIAgent class** — ~9,200 lines in one file is a maintenance concern
6. **No native Windows support** — Requires WSL2
7. **Steeper setup** — Requires more technical comfort than `npm install -g`
8. **Smaller community** — Newer project with less ecosystem momentum

### OpenClaw

**Strengths:**
1. **Channel breadth** — 25+ messaging platforms is unmatched; if you want your assistant everywhere, this is it
2. **Companion apps** — Native macOS, iOS, Android apps provide a polished client experience
3. **Control UI** — Web-based dashboard for visual management
4. **Live Canvas** — A2UI for agent-driven visual workspaces is genuinely innovative
5. **Massive Plugin SDK** — 200+ typed exports provide deep extensibility
6. **Corporate backing** — Sponsors include OpenAI, GitHub, NVIDIA, Vercel
7. **Mature ecosystem** — 100k+ stars, ClawHub marketplace, active community
8. **Easy onboarding** — `npm install -g` + `openclaw onboard` gets you running fast
9. **Multi-agent routing** — Can route different channels to different agent instances
10. **Voice integration** — Voice Wake + Talk Mode on native apps

**Weaknesses:**
1. **No self-improving skills** — Skills don't learn from experience; purely manual/marketplace
2. **No RL training infrastructure** — Not research-ready out of the box
3. **No session branching** — Can't fork conversations
4. **Complex codebase** — 1500+ scripts in `package.json`; the Plugin SDK alone has 200+ exports
5. **Node.js dependency hell** — Massive `node_modules`, complex build chain (tsdown, oxlint, oxfmt, vitest, madge)
6. **No explicit iteration budgets** — Provider-dependent limits; harder to control costs
7. **Weaker memory** — Vector similarity (LanceDB) is good but lacks the structured 3-layer approach with FTS5 + skill creation
8. **Gateway overhead** — The Gateway + Agent Runtime separation adds latency and complexity for single-user setups
9. **Overengineered for individuals** — The multi-agent routing, DM pairing, and group policies are enterprise features that add complexity for personal use
10. **Build complexity** — Building from source requires navigating tsdown, vite, xcodegen, gradle, and more

---

## 9. Brutal Honest Review

### Hermes Agent — The Honest Truth

**What it does brilliantly:**

Hermes Agent is the only open-source agent that genuinely learns. The closed loop of skill creation → self-improvement → memory nudges → session search is not a gimmick — it's a real architectural commitment that shows in the code. The `IterationBudget` system is beautifully designed: thread-safe, refundable, with grace calls. The prompt caching strategy (frozen system prompt, JSON normalization, agent reuse) is the work of someone who has paid real API bills. The Atropos RL integration makes this the only agent you can actually train, which is why Nous Research built it — they're training the next generation of tool-calling models on this infrastructure.

**What needs work:**

The `AIAgent` class at ~9,200 lines is a god class. It's well-organized internally but it's a maintenance time bomb. The Python-only stack means slower cold starts and more memory than a Node.js equivalent. The lack of any visual interface (no web UI, no companion apps, no canvas) makes it feel like a tool for engineers, by engineers. The messaging gateway has 18 adapters, which is impressive, but OpenClaw has 25+ and ships companion apps — if you want your assistant on your phone, Hermes can't do that natively. The installation via bash script is less clean than `npm install -g`.

**Bottom line:** Hermes Agent is the smarter agent. It's what you want if you care about an agent that builds knowledge over time, costs less to run (prompt caching), and can be used for ML research. But it's rougher around the edges, has no visual interface, and requires more technical comfort.

### OpenClaw — The Honest Truth

**What it does brilliantly:**

OpenClaw is the most complete personal assistant platform in open source. 25+ channels, native apps on every major platform, a web control UI, Live Canvas, voice wake words — it's an appliance that just works. The Plugin SDK is a masterpiece of TypeScript engineering with 200+ typed subpath exports that enforce boundary correctness at compile time. The multi-agent routing system is genuinely useful for teams. The onboarding experience is frictionless. Corporate sponsorship from OpenAI, GitHub, and NVIDIA means this project isn't going away.

**What needs work:**

The codebase is overengineered to a concerning degree. The `package.json` has 1500+ scripts — that's not a sign of good health, that's a sign of complexity that has outpaced maintainability. The Plugin SDK with 200+ exports creates a massive API surface that's expensive to maintain and easy to break. The lack of self-improving skills means your assistant stays as smart as day one — it never learns from its mistakes. There's no RL training infrastructure, so you can't actually improve the underlying model behavior. The Gateway-centric architecture adds latency for the common single-user case where you don't need inter-process communication. The build chain (tsdown → oxlint → oxfmt → vitest → jscpd → madge → xcodegen → gradle) is a house of cards that's painful to debug.

**Bottom line:** OpenClaw is the more polished product. It's what you want if you need an assistant that's present on every platform with a beautiful interface. But beneath the polish is a complexity monster, and the agent itself doesn't learn or grow — it's a sophisticated message router more than an intelligent agent.

### The Uncomfortable Comparison

| Question | Winner | Why |
|----------|--------|-----|
| **Which is smarter?** | Hermes Agent | Self-improving skills, 3-layer memory, session branching |
| **Which is prettier?** | OpenClaw | Control UI, Canvas, companion apps |
| **Which costs less to run?** | Hermes Agent | Prompt caching is a first-class concern with measurable savings |
| **Which has more channels?** | OpenClaw | 25+ vs 18 |
| **Which is easier to set up?** | OpenClaw | `npm install -g` vs bash script + Python |
| **Which is more maintainable?** | Hermes Agent | Clean registry pattern vs 200+ Plugin SDK exports |
| **Which is more extensible?** | OpenClaw | Plugin SDK is more structured; Hermes' self-registering is simpler but less typed |
| **Which handles research?** | Hermes Agent | Atropos RL, batch runner, trajectory compression |
| **Which handles teams?** | OpenClaw | Multi-agent routing, DM pairing, group policies |
| **Which will you still be using in 2 years?** | Depends | Hermes if you value intelligence; OpenClaw if you value presence |

---

## 10. Who Should Use What?

### Choose Hermes Agent if you are:

- A **developer/researcher** who wants an agent that learns from your workflow
- Running **ML research** and need RL training environments
- **Cost-conscious** and care about prompt caching optimization
- Working primarily from the **terminal** and don't need native mobile apps
- Running workloads on **remote infrastructure** (SSH, Modal, Daytona, Docker)
- Building with **Nous Research models** and want tight integration
- A **single user** who wants a personal agent that grows with you
- Comfortable with **Python** and Unix environments

### Choose OpenClaw if you are:

- A **non-technical user** who wants a polished setup experience
- Running a **business** that needs an assistant across 25+ channels
- Wanting **companion apps** on macOS, iOS, and Android
- A **team** that needs multi-agent routing per channel/account
- Building on the **Plugin SDK** with TypeScript
- Needing a **visual control plane** (Control UI, Canvas)
- Preferring **Node.js** infrastructure and `npm` ecosystem
- Wanting the safety of **corporate-sponsored open source** (OpenAI, GitHub, NVIDIA)

---

## 11. Migration Path

Hermes Agent provides a built-in migration tool for OpenClaw users:

```bash
hermes claw migrate              # Interactive migration
hermes claw migrate --dry-run    # Preview what gets migrated
hermes claw migrate --preset user-data   # Migrate without secrets
hermes claw migrate --overwrite  # Overwrite existing conflicts
```

**What gets migrated:**
- `SOUL.md` persona file → Hermes identity
- `MEMORY.md` and `USER.md` entries → Hermes memory
- User-created skills → `~/.hermes/skills/openclaw-imports/`
- Command allowlist → Hermes approval patterns
- Messaging settings → Platform configs, allowed users
- API keys → Allowlisted secrets (Telegram, OpenRouter, OpenAI, Anthropic, ElevenLabs)
- TTS assets → Audio files
- Workspace instructions → `AGENTS.md`

The migration is also available as an **interactive skill** (`openclaw-migration`) that provides agent-guided migration with dry-run previews.

There is **no reverse migration path** (Hermes → OpenClaw) at this time.

---

## 12. Verdict

**Hermes Agent** and **OpenClaw** are not really competitors — they're different answers to different questions.

**Hermes Agent** answers: *"How do I build an AI agent that gets smarter over time, runs anywhere, and can be used for real ML research?"*

**OpenClaw** answers: *"How do I build a personal assistant that's always available on every platform I use, with a beautiful interface?"*

If forced to pick one:

- **For technical users building personal agents**: Hermes Agent wins on intelligence, cost efficiency, and research capability
- **For teams/businesses needing multi-channel presence**: OpenClaw wins on channel breadth, companion apps, and enterprise features
- **For the future**: Hermes Agent's self-improving loop is the more interesting bet — an agent that learns is fundamentally more valuable than one that merely routes messages, and it's only a matter of time before the UX gap closes

Both are MIT-licensed, both are actively maintained, and both are worth trying. The fact that Hermes ships a migration tool from OpenClaw tells you where they think the users are coming from — and where they think the market is heading.

---

*This comparison was generated from direct source code analysis of both codebases at `/Users/margishah/Agents Architecture/hermes-agent/` and `/Users/margishah/Agents Architecture/openclaw/`, supplemented by official documentation and community reviews.*
