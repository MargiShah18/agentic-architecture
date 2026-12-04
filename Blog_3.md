I Opened Both Codebases Side by Side. Here's How OpenClaw and Hermes Agent Are Actually Built.
Margi Shah
@MargiShah_18
·
Apr 14

In my first blog I went deep into OpenClaw's four layer architecture. The Gateway as the central nervous system, Pi as the reasoning agent, the event queue and the heartbeat system. This time i wanted to answer a question that's been sitting in my head since long. Openclaw and Hermes Agent both are solving the same problem, both are persistent self-hosted hosted AI agent that runs on your machine talks to you through the apps you already use.

So I opened both side by side. 1.28 million lines of OpenClaw TypeScript on one screen. Hermes Agent Python on the other, with its core agent logic living in a single ~10,500-line file. And honestly what I found wasn't just a difference in language or framework choice. These two projects made opposite bets on what the most important part of an agent should be.

Let me walk through both architectures the same way I did for OpenClaw and Claude Code. Layer by layer.

The Core Bet

Before we get into the layers, there's one thing you need to understand because everything else follows from it.

        OpenClaw                           Hermes Agent
        ════════                           ════════════

    ┌──────────────┐                   ┌──────────────┐
    │   GATEWAY    │ ◄── The Boss      │   AI BRAIN   │ ◄── The Boss
    │  (WebSocket  │                   │  (AIAgent    │
    │   @ :18789)  │                   │   class)     │
    └──────┬───────┘                   └──────┬───────┘
           │                                  │
           ▼                                  ├──► Tools
    ┌──────────────┐                          ├──► Memory
    │   AI BRAIN   │ ◄── Lives inside         ├──► Skills
    │  (Pi Agent)  │                          ├──► Gateway Adapters
    └──────┬───────┘                          └──► Learning Loop
           │
           ├──► Tools
           ├──► Memory
           └──► Channel Adapters

In OpenClaw the Gateway is the boss. The AI brain lives underneath it, as a separate runtime called Pi. The Gateway decides what happens, where messages go, which agent handles what. The AI is one component in a larger orchestration system.

In Hermes Agent the AI brain IS the boss. There is no gateway sitting on top. The agent owns the conversation loop directly. Everything else, the messaging platforms, the tools, the memory, hangs off the agent, not off a control plane.

OpenClaw is the body. Pi is the brain. But in Hermes, there is no body. The brain is the whole thing.

That single difference explains almost everything about how these two codebases feel when you read them.

OpenClaw's Architecture (Quick Recap)

I covered this in detail in Blog 1 so I will keep it short here. Four layers.

I/P ──► Gateway ──► Agent Runtime (Pi)
                ──► Channel Adapters (25+)
                ──► Plugin SDK (200+ exports)

Layer 1 is the Channels. 25+ messaging platform adapters that normalize incoming messages into a standard format. WhatsApp, Telegram, Discord, Slack, iMessage, Signal, and many more.

Layer 2 is the Gateway. A WebSocket server at port 18789. The central nervous system. It handles five types of inputs: human messages, heartbeats, cron jobs, internal state change hooks, and external webhooks. Everything is an event.

Layer 3 is the Agent Runtime where Pi lives. The agentic loop runs here. Model receives a prompt, decides what to do, calls a tool, gets the result, decides what to do next.

Layer 4 is Memory. SOUL.md for personality and behavioral rules. MEMORY.md for facts about you and your preferences.

The key architectural choice is that the Gateway coordinates everything. The agent runtime is intentionally separated as an embedded process. State lives in JSON files with atomic writes. globalThis-backed singletons coordinate in-process. The Gateway is the load-bearing wall.

Now let me show you how Hermes does the same job completely differently.

Hermes Agent's Architecture: The Five Layers

Hermes doesn't have a gateway layer on top. The agent IS the top. One Python class called AIAgent in run_agent.py (~10,500 lines) owns everything.

    ┌──────────────────────────────────────────┐
    │         HERMES — THE WHOLE THING          │
    │                                           │
    │   User ──► AIAgent                        │
    │                ├──► Conversation Loop      │
    │                ├──► Prompt System          │
    │                ├──► 46 Tools (43 toolsets) │
    │                ├──► Memory (3 notebooks)   │
    │                ├──► Learning Loop (skills) │
    │                ├──► 18+ Platform Adapters  │
    │                └──► Sub-agents             │
    └──────────────────────────────────────────┘

Layer 1: The Conversation Loop

OpenClaw's loop runs inside a Gateway that manages everything. Hermes has no Gateway. The agent runs a simple while loop directly.

    ┌───────────────────────────────────────────┐
    │        HERMES CONVERSATION LOOP            │
    │                                            │
    │   User message                             │
    │       │                                    │
    │       ▼                                    │
    │   Budget check (90 max) ── out? ── GRACE   │
    │       │                            CALL    │
    │       ▼                                    │
    │   Interrupt check ────── new msg? ── STOP  │
    │       │                                    │
    │       ▼                                    │
    │   LLM call                                 │
    │       │                                    │
    │   tool calls? ──► execute ──► loop back    │
    │   text reply? ──► RETURN final answer      │
    └───────────────────────────────────────────┘

Three things make this simple loop interesting.

Budget. Each turn gets 90 LLM calls max. Like a prepaid card. When it runs out the agent gets one final "grace call" to summarize what it accomplished. OpenClaw has no ceiling, the loop runs until the provider stops it.

Interrupt. Every iteration checks if the user sent a new message. If yes, stop gracefully. OpenClaw does this at the Gateway level. Hermes does it inside the loop.

Compression. If the conversation gets too long, Hermes prunes old tool results, protects the recent messages, and summarizes the middle. If still too long after three passes, it splits the session and links the new one to the parent. OpenClaw handles this at the Gateway layer.

In OpenClaw the Gateway manages session lifecycle. In Hermes the agent manages its own.

Layer 2: The Prompt System

Before the loop starts, Hermes builds a system prompt and caches it for the entire session. OpenClaw rebuilds its prompt every turn, loading only the skills relevant to that turn. Hermes takes the opposite approach: load everything once, never change it, maximize cache hits.

    ┌─────────────────────────────────────────┐
    │     HERMES SYSTEM PROMPT (cached)       │
    │                                         │
    │  1. SOUL.md (identity/personality)      │
    │  2. Tool guidance + enforcement rules   │
    │  3. User/gateway system prompt          │
    │  4. MEMORY.md + USER.md snapshots       │
    │  5. External memory provider block      │
    │  6. Skills manifest                     │
    │  7. Context files                       │
    │  8. Date + environment + platform       │
    │                                         │
    │  Built once. Reused every turn.         │
    │  Only rebuilt on compression or         │
    │  model switch.                          │
    └─────────────────────────────────────────┘

Why does this matter? Anthropic's API supports up to four cache breakpoints. If the beginning of your prompt is identical across calls, the provider skips reprocessing those tokens. Hermes places four breakpoints (system prompt + last 3 messages) and keeps the system prompt stable, so every turn after the first is a cache hit.

    OpenClaw:                         Hermes:
    Turn 1: [sys + skill A + B]       Turn 1: [cached sys prompt]
    Turn 2: [sys + skill C]           Turn 2: [cached sys prompt] ◄── hit
    Turn 3: [sys + skill A + D]       Turn 3: [cached sys prompt] ◄── hit
    prefix changes → fewer hits       prefix stable → max hits

Two more cache optimizations. Hermes sorts JSON tool-call arguments alphabetically before sending them to the API, so two identical calls with different key ordering still hit the cache. And the gateway reuses the same AIAgent object for the same session, so the cached prompt survives across turns without rebuilding.

OpenClaw's approach keeps prompts lean. Hermes' approach keeps prompts cached. Different trade-off, same goal: control your API bill.

Layer 3: The Tool System

OpenClaw has a massive Plugin SDK with 200+ typed exports and JSON manifests. Hermes takes a simpler approach: 46 built-in tools organized into 43 toolsets, with more added at runtime through MCP servers and plugins.

    OpenClaw tools:                    Hermes tools:
    Plugin SDK + JSON manifests        singleton ToolRegistry
    200+ typed exports                 46 tools, self-register at import
    Zod + TypeBox validation           optional check_fn per tool
    ─────────────────────              ─────────────────────────
    Massive, very typed                Simple, self-discovering

In Hermes each tool module calls register() on a global ToolRegistry when it is imported. A tool can have an optional check_fn that tests if it is available at runtime. Missing an API key? That tool quietly disappears. No check_fn means always available.

The bigger surprise is where the agent runs your commands.

    OpenClaw: 2 backends               Hermes: 6 backends
    ┌────────────┐                     ┌────────────────────┐
    │ Local      │                     │ Local              │
    │ Docker     │                     │ Docker             │
    └────────────┘                     │ SSH (remote server)│
                                       │ Singularity (HPC)  │
                                       │ Modal (serverless)  │
                                       │ Daytona (dev env)   │
                                       └────────────────────┘

OpenClaw runs commands on your machine or in Docker. Hermes can run commands on a remote server over SSH, on a university HPC cluster via Singularity, or in a serverless function on Modal. It can also be deployed on Android via Termux (using the local backend on the device). The agent does not just reach out to services, it can run ON them.

For browser automation Hermes has 10 dedicated browser tools. For parallelism, when the model returns multiple tool calls at once, a heuristic decides whether to run them in parallel (via ThreadPoolExecutor) or serialize them. Reads parallelize freely. Writes parallelize too, unless they target overlapping file paths.

Layer 4: Memory (The Three Notebooks)

This is where the two architectures diverge most visibly.

OpenClaw has two memory files (SOUL.md for personality, MEMORY.md for facts) plus a Dreaming system that runs overnight. Three phases, Light, REM, and Deep, score and promote memories using six weighted factors. Only the Deep phase writes to MEMORY.md. Sophisticated, but it costs extra API calls every day.

    OpenClaw memory:                   Hermes memory:
    SOUL.md + MEMORY.md                MEMORY.md + USER.md + Skills
    + Dreaming (daily background LLM)  + optional background review
    ────────────────────────           ────────────────────────────
    Costs extra daily                  Lighter-weight maintenance

Hermes has three notebooks instead of two.

    📓 MEMORY.md — facts you told it (timezone, language,
       project conventions). Snapshot frozen into the system
       prompt at session start. Writes update the file on
       disk but do not change the prompt mid-session.

    👤 USER.md — who you are. Your style, preferences, what
       frustrates you. Built-in as a local file. Optionally
       supplemented by an external provider like Honcho
       (dialectic cross-session modeling), Mem0, or
       Hindsight. Only one external provider active at a
       time, always additive to the built-in store.

    📝 Skills — how-to documents written BY the agent after
       complex tasks. Retrieved via filesystem scan. Can be
       refined when the agent or a background review notices
       they are outdated or incomplete.

The file-based memory itself (MEMORY.md, USER.md) is free to maintain — just disk writes, no LLM calls. However, Hermes does run an optional background review after some turns (a lightweight agent fork, max 8 iterations) that can trigger memory or skill updates. This is much cheaper than OpenClaw's daily Dreaming cycle, but it is not zero-cost.

Layer 5: The Learning Loop

In OpenClaw skills are static. Humans write them, share them on ClawHub, other people install them. The skill never changes after that.

In Hermes the agent writes its own skills.

    THE LEARNING LOOP
    ═════════════════
    1. You give a task
    2. Agent executes (tools, browse, code)
    3. Every 10 iterations → background review:
       "Was this complex? Should I save how I did it?"
    4. If yes → write a SKILL.md to ~/.hermes/skills/
    5. Next similar task → find the skill → follow it
       → fewer tool calls → refine the skill after use

    do → reflect → save skill → recall → refine → repeat

The prompt tells the agent to save skills after complex tasks (5+ tool calls, tricky errors, non-trivial workflows). This is guidance, not a hard-coded gate. The agent decides.

Neither approach is obviously wrong. OpenClaw's gives you a massive community marketplace with thousands of skills. Hermes' gives you skills personalized to your specific workflow that improve the more you use them.

But there is a real technical consequence. Because Hermes' skills are designed to capture the steps that worked (numbered steps, exact commands, pitfalls), the agent has a procedure to follow instead of rediscovering one from scratch. This should mean fewer tool calls for similar tasks over time, though it is not architecturally guaranteed — it depends on how well the model follows the skill.

OpenClaw's Dreaming system decides what to remember. Hermes' learning loop decides what to do with what it remembers. One optimizes storage. The other optimizes execution.

How Session Persistence Works

    OpenClaw:                          Hermes:
    JSON + JSONL files                 SQLite + WAL mode
    Atomic writes (temp→fsync→rename)  BEGIN IMMEDIATE + jittered retry
    LanceDB for cross-session recall   FTS5 for cross-session recall
    (semantic similarity)              (exact keyword search)

OpenClaw stores sessions in JSON/JSONL files with atomic writes. Cross-session recall uses LanceDB vector search, which is good at semantic similarity ("find conversations about deployment") but weaker at exact keywords.

Hermes stores everything in SQLite with WAL mode and FTS5. Schema is at version 6 with migrations. When the agent needs to recall a previous session, it runs a full-text keyword search across its entire conversation history and summarizes the results. No separate vector database needed.

Hermes also supports session branching. The /branch command creates a copy of the current session you can explore independently. The data model supports tree structures natively (parent_session_id foreign key), not just linear histories.

The Gateway Comparison

Both connect to messaging platforms. The architecture is inverted.

    OpenClaw:                          Hermes:
    platforms → Gateway → Pi → tools   platforms → AIAgent → tools
    Gateway is the boss                AIAgent is the boss
    25+ platforms                      18+ platforms

In OpenClaw the Gateway is a WebSocket server that handles routing, sessions, events, heartbeats, cron, and webhooks. The agent is a child process. Adding a platform means conforming to the Gateway's interface, which gives you session routing and event queuing for free.

In Hermes the AIAgent is the primary process. The GatewayRunner is a thin adapter layer. Each platform (WhatsApp, Telegram, Discord, Slack, Signal, iMessage via BlueBubbles, WeChat, Email, SMS, and more) has a BasePlatformAdapter subclass that normalizes messages and passes them straight to the agent. The agent has its own built-in cron scheduler. Less infrastructure, but also less complexity in between.

The Multi-Agent Story

Both support sub-agents. OpenClaw gives you flexibility. Hermes gives you guard rails.

        OpenClaw                              Hermes Agent
        ════════                              ════════════

   ┌──────────────┐                      ┌──────────────┐
   │  MAIN AGENT  │                      │  MAIN AGENT  │
   │  (the boss)  │                      │  (the boss)  │
   └──┬───┬───┬───┘                      └──┬───┬───┬───┘
      │   │   │                             │   │   │
      ▼   ▼   ▼                             ▼   ▼   ▼
   ┌────┐┌────┐┌────┐                   ┌────┐┌────┐┌────┐
   │Sub ││Sub ││Sub │                   │Sub ││Sub ││Sub │
   │ 1  ││ 2  ││ 3  │                   │ 1  ││ 2  ││ 3  │
   └─┬──┘└────┘└────┘                   └────┘└────┘└────┘
     │                                      max 3 helpers (default)
     ▼                                      max 2 levels deep
   ┌────┐                                   can't use
   │Sub │  ◄── Can go deeper                dangerous tools
   │1.1 │      (configurable)               each gets own budget
   └────┘                                   (50 iterations)
         Can talk to each
         other through the
         Gateway

   Also has "Task Flows" —
   durable orchestration that
   survives crashes

OpenClaw's Gateway coordinates a supervisor tree. Agents can pass messages to each other. Depth is configurable. Task Flows add crash-safe orchestration on top.

Hermes creates a fresh AIAgent for each child task. Children can only use tools the parent has, minus blocked ones (delegation, clarify, memory, code_execution). Max depth is 2. Each child gets its own IterationBudget capped at 50 by default. The defaults prevent exponential cost growth while remaining configurable.

What Actually Differs at the DNA Level

    ┌────────────────────────────┬─────────────────────────────┐
    │        OpenClaw            │       Hermes Agent          │
    ├────────────────────────────┼─────────────────────────────┤
    │ Boss: Gateway (WebSocket)  │ Boss: AIAgent (Python class)│
    │ Brain: Pi (separate)       │ Brain: IS the boss          │
    │ Loop: async, no ceiling    │ Loop: sync, 90 budget+grace │
    │ Prompt: dynamic per turn   │ Prompt: cached per session  │
    │ Tools: Plugin SDK (200+)   │ Tools: Registry (46 built-in│
    │   2 exec backends          │   6 exec backends)          │
    │ Memory: Dreaming (LLM)     │ Memory: 3 notebooks (free)  │
    │ Skills: static, human      │ Skills: dynamic, agent      │
    │ Storage: JSON + LanceDB    │ Storage: SQLite + FTS5      │
    │ Platforms: 25+             │ Platforms: 18+              │
    │ Sub-agents: flexible depth │ Sub-agents: depth 2, capped │
    │ Codebase: TS, 1.28M lines  │ Codebase: Python, ~10.5K   │
    └────────────────────────────┴─────────────────────────────┘

These are not feature differences. They are structural choices.

OpenClaw separates the Gateway from the Agent. The platform layer and the AI layer evolve independently. You can add platforms without touching the agent. But state has to cross a WebSocket boundary. The coordination overhead is real.

Hermes keeps everything in one process. One ~10,500-line file owns sessions, memory, tools, and adapters. Dramatically simpler to understand. But the AIAgent class is a god object, elegant for velocity, risky at scale.

OpenClaw's memory costs money every day (Dreaming uses background LLM calls). Hermes' memory is free after the conversation ends.

OpenClaw's skills are static. Hermes' skills evolve.

OpenClaw's prompts are lean. Hermes' prompts are cached.

These are genuine trade-offs, not one-is-better situations. OpenClaw bets that the platform orchestration layer is the most important thing to get right. Hermes bets that the learning loop is.

