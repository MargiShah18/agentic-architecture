# System Map — What We're Actually Building

This document maps out the full picture of what our app needs to do, how memory fits into each part, and the critical question: **does our infrastructure need to change based on which underlying agent (Claude, Codex, OpenClaw, Hermes) the user picks?**

---

## The Three Pillars of Our App

We're not building one thing. We're building three interconnected systems, plus a knowledge base layer.

```
┌─────────────────────────────────────────────────────────────┐
│                      OUR APPLICATION                        │
│                                                             │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐    │
│  │   PILLAR 1   │   │   PILLAR 2   │   │   PILLAR 3   │    │
│  │              │   │              │   │              │    │
│  │     Agent    │   │   General    │   │   Chat that  │    │
│  │ Orchestration│   │     Chat     │   │   triggers   │    │
│  │              │   │  (ChatGPT-   │   │ orchestration│    │
│  │  Project +   │   │    like)     │   │              │    │
│  │  Task based  │   │              │   │  (Multica-   │    │
│  │              │   │              │   │   like)      │    │
│  │  Memory:     │   │  Memory:     │   │              │    │
│  │  • Project   │   │  • Chat      │   │  Memory:     │    │
│  │  • Task      │   │    history   │   │  • Both      │    │
│  │  • (mostly   │   │  • User      │   │              │    │
│  │     scoped)  │   │    profile   │   │              │    │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘    │
│         │                  │                  │            │
│         └────────┬─────────┴──────────────────┘            │
│                  ▼                                         │
│         ┌──────────────────┐                               │
│         │  KNOWLEDGE BASE  │                               │
│         │   (Karpathy-     │                               │
│         │    Gist style,   │                               │
│         │    like Cabinet) │                               │
│         └──────────────────┘                               │
└─────────────────────────────────────────────────────────────┘
```

### Pillar 1: Agent Orchestration

Multi-step task execution. Project-scoped. Task-scoped. Like Multica.

- **Project memory matters**: codebase conventions, project history, prior decisions
- **Task memory mostly doesn't matter**: each task is a discrete unit; cross-task memory often pollutes
- **Default**: No memory across tasks unless explicitly opted in
- **Surface**: Task queue, project workspace, file artifacts

### Pillar 2: General Chat (ChatGPT-like)

Conversational. Personalized. Long-running relationship with the user.

- **Chat memory matters a lot**: continuity within a session, learning across sessions
- **User profile matters**: preferences, style, recurring interests
- **Default**: With Memory (the conditional memory toggle from `memory.md`)
- **Surface**: Chat threads, message history, profile view

### Pillar 3: Chat That Triggers Orchestration

The bridge. User chats, but conversation can spawn tasks/projects.

- Inherits both pillar 1 and pillar 2 memory
- Chat carries memory forward; tasks spawned from chat default to no-memory unless tagged "project"
- This is the most powerful and the hardest to design right

### The Knowledge Base Layer (Karpathy-Gist style)

A user-curated or agent-curated reference store. Like Cabinet's KB but cleaner.

- Markdown documents, snippets, decisions, patterns
- Searchable, embedded, retrievable
- Agents can read AND write to it (with user approval)
- Cross-cuts all three pillars

---

## The Big Question: Underlying Agents Bring Their Own Memory

When a user picks **OpenClaw** or **Hermes** as the agent, we hit a critical realization:

> **These agents already have full memory systems built in. They are not just LLMs — they are agents with their own persistence, retrieval, and consolidation.**

Let me show what each agent brings to the table.

### What Claude (raw API) Brings

```
┌──────────────────────────────┐
│  Claude API                  │
│                              │
│  Memory:    None             │
│  Retrieval: None             │
│  Storage:   None             │
│                              │
│  → Stateless every call      │
│  → We supply 100% of memory  │
└──────────────────────────────┘
```

**Implication for us:** Our full three-tier memory system applies. We do everything.

### What Codex (raw API) Brings

```
┌──────────────────────────────┐
│  Codex / Responses API       │
│                              │
│  Memory:    None             │
│  Retrieval: None             │
│  Storage:   None             │
│                              │
│  → Stateless every call      │
│  → We supply 100% of memory  │
└──────────────────────────────┘
```

**Implication for us:** Same as Claude. Our memory system is the only memory.

### What Claude Code / Codex CLI Brings (Multica-style)

```
┌──────────────────────────────┐
│  Claude Code / Codex CLI     │
│                              │
│  Memory:    Session-scoped   │
│             via session_id   │
│  Retrieval: Within session   │
│  Storage:   Local CLI cache  │
│                              │
│  → We pass session_id        │
│  → CLI restores its context  │
└──────────────────────────────┘
```

**Implication for us:** Within a single resumed session, the CLI handles memory. Across sessions, we still need to provide memory. This is what Multica does.

### What OpenClaw Brings

OpenClaw is a **full agent platform** with its own memory system. From exploring the code:

```
┌─────────────────────────────────────────────────┐
│  OpenClaw                                       │
│                                                 │
│  Long-term:  MEMORY.md (workspace-scoped)       │
│  Daily log:  memory/YYYY-MM-DD.md               │
│  Diary:      DREAMS.md (consolidated)           │
│  Index:      SQLite + FTS / sqlite-vec          │
│  Tools:      memory_search, memory_get          │
│                                                 │
│  AUTO-DREAM (the killer feature):               │
│    Background cron → triggers heartbeat event   │
│    → light phase → REM phase → deep phase       │
│    → consolidates short-term into MEMORY.md     │
│    → optional poetic Dream Diary narrative      │
│                                                 │
│  Plugin slots: memory-core, memory-lancedb,     │
│                memory-wiki                      │
│                                                 │
│  Workspace = Project (each workspace has its    │
│  own memory files)                              │
└─────────────────────────────────────────────────┘
```

**OpenClaw scopes memory to its workspace directory.** A workspace ≈ a project. So if we use OpenClaw as the underlying agent, **OpenClaw IS our project memory layer for that conversation.**

The "auto dream" mechanism is essentially what we'd have to build ourselves with the three-tier system — but OpenClaw already does it.

### What Hermes Brings

```
┌─────────────────────────────────────────────────┐
│  Hermes                                         │
│                                                 │
│  Curated:    MEMORY.md (~2200 chars, bounded)   │
│  User prefs: USER.md (~1375 chars, bounded)     │
│  Sessions:   SQLite + FTS5 (full-text only,     │
│              no vectors by default)             │
│  Recall:     session_search tool (LLM-summarized│
│              old conversations)                 │
│  Tools:      memory (add/replace/remove/read)   │
│                                                 │
│  REFLECTION:                                    │
│    Background "nudge" thread every N turns      │
│    Spawns a second AIAgent to review the        │
│    conversation and decide what to memorize     │
│                                                 │
│  Plugin providers: holographic (HRR vectors),   │
│                    retaindb (hybrid)            │
│                                                 │
│  Profile (HERMES_HOME) = scope boundary         │
└─────────────────────────────────────────────────┘
```

**Hermes is more conservative than OpenClaw.** It bounds memory to keep system prompts cache-friendly. It uses a frozen snapshot per session to avoid prefix-cache invalidation.

---

## Comparison: Memory Capabilities by Agent

| Capability | Claude API | Codex API | Claude Code | OpenClaw | Hermes |
|---|---|---|---|---|---|
| Conversational memory | None | None | Within session | Workspace-wide | Profile-wide |
| Cross-session memory | None | None | None | MEMORY.md | MEMORY.md |
| User profile | None | None | None | Via plugins | USER.md |
| Vector / semantic search | None | None | None | Built-in (sqlite-vec / lancedb) | Plugin only |
| Background consolidation | None | None | None | **Auto-dream** (cron + phases) | Reflection nudge thread |
| Memory tools for the model | None | None | Limited | memory_search, memory_get | memory tool |
| Knowledge base | None | None | Files in workdir | memory-wiki plugin | Skills system |
| User-editable | n/a | n/a | n/a | Yes (markdown files + UI) | Yes (markdown files) |

---

## The Architectural Question: Do We Need Different Infrastructure Per Agent?

**Short answer: No, but our memory layer needs to be aware of what the agent provides.**

### Option A: One Memory System, We Always Run It (Heavy)

```
       User picks agent
             │
             ▼
    ┌──────────────────┐
    │  Our Memory      │
    │  (3-tier)        │
    │                  │  ← Always builds full prompt context
    │  • Hot           │
    │  • Warm          │
    │  • Cold          │
    └────────┬─────────┘
             │
             ▼
    ┌──────────────────┐
    │  Agent (any)     │
    │                  │  ← Receives full context every time
    │  • Claude API    │
    │  • OpenClaw      │
    │  • Hermes        │
    └──────────────────┘
```

**Problems:**
- Wastes tokens when OpenClaw already injects MEMORY.md
- Conflicts with Hermes's frozen snapshot (we'd be invalidating its prefix cache)
- Pays for embedding/extraction we don't need
- Duplicates memory storage

### Option B: Delegate Entirely to the Agent (Too Light)

```
       User picks agent
             │
             ▼
    ┌──────────────────┐
    │  Our app:        │
    │  Just route msgs │
    │  Store nothing   │
    └────────┬─────────┘
             │
             ▼
    ┌──────────────────┐
    │  Agent           │
    │  Has its own     │  ← Agent does all memory work
    │  memory          │
    └──────────────────┘
```

**Problems:**
- Doesn't work for raw Claude/Codex (they have no memory)
- Each agent has different formats/scopes — user can't switch agents mid-conversation
- We can't show a unified memory UI to the user
- Knowledge base can't be shared across agents

### Option C: Layered Memory — What We Should Actually Do

Two distinct memory layers, with the agent's layer being optional:

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  PLATFORM MEMORY (always ours, agent-agnostic)           │
│  ─────────────────────────────────────────────           │
│  • Chat history (in our DB)                              │
│  • User profile (cross-agent)                            │
│  • Knowledge base (KB)                                   │
│  • Conversation metadata                                 │
│  • Memory mode preferences                               │
│                                                          │
└─────────────────────┬────────────────────────────────────┘
                      │
                      │  At inference time:
                      │  • Build context based on memory_mode
                      │  • Detect if agent has its own memory
                      │  • If yes: pass minimal supplementary
                      │  • If no: pass full memory pack
                      │
                      ▼
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  AGENT MEMORY (optional, agent-specific)                 │
│  ─────────────────────────────────────────────           │
│                                                          │
│  Claude API     → none, we feed everything               │
│  Codex API      → none, we feed everything               │
│  Claude Code    → CLI session, we just pass session_id   │
│  OpenClaw       → MEMORY.md + dreaming, we feed minimal  │
│  Hermes         → MEMORY.md + USER.md, we feed minimal   │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

Same database. Same chat UI. Same KB. Different prompt-building strategy per agent.

---

## How Each Agent Maps Into Our System

### Claude API (raw)

```
Our memory:    FULL (we provide 100%)
Agent memory:  None
Cost:          Highest token cost — we send all context
Use case:      When user wants OUR memory experience, not the
               agent's opinions about what to remember
```

### Codex API (raw)

```
Our memory:    FULL (we provide 100%)
Agent memory:  None
Cost:          Same as Claude API
Use case:      Same as Claude API — coding-focused variant
```

### Claude Code CLI (Multica-style)

```
Our memory:    Cross-session memory we provide; session memory CLI handles
Agent memory:  Within-session conversation cache (free for us)
Cost:          Low per-turn (we send little; CLI restores from cache)
Use case:      Long task work where session continuity matters and
               our cross-session memory adds personalization
```

### OpenClaw

```
Our memory:    Lightweight — KB pointers, user profile summary, recent chat
Agent memory:  Heavy — workspace MEMORY.md + dreaming + sqlite-vec
Cost:          Medium — OpenClaw consolidates in background
                       (extra LLM cost during dreaming)
Use case:      Project-heavy work where the agent should maintain its own
               long-term project memory and consolidate over time
```

### Hermes

```
Our memory:    Lightweight — KB pointers, recent chat history
Agent memory:  Bounded — MEMORY.md (~2200 chars) + USER.md (~1375 chars)
Cost:          Low — Hermes deliberately bounds memory for token efficiency
Use case:      Personal assistant style where bounded, curated memory
               beats unbounded retrieval
```

---

## Memory Routing Logic (Pseudocode)

```python
def build_prompt(message, session, agent_choice):
    # 1. Always include our platform memory based on memory_mode
    if session.memory_mode == 'off':
        platform_context = build_sliding_window(session)
    elif session.memory_mode == 'on':
        platform_context = build_three_tier(session, user)
    elif session.memory_mode == 'project':
        platform_context = build_project_scoped(session, project)
    
    # 2. Adjust based on what the agent brings
    agent_capabilities = AGENT_CAPABILITIES[agent_choice]
    
    if agent_capabilities.has_long_term_memory:
        # OpenClaw, Hermes: drop the warm tier we'd inject;
        # agent has its own
        platform_context = strip_semantic_memory(platform_context)
    
    if agent_capabilities.has_user_profile:
        # Hermes: drop our user profile;
        # let USER.md handle it (sync periodically)
        platform_context = strip_user_profile(platform_context)
    
    if agent_capabilities.has_session_resume:
        # Claude Code: agent CLI handles within-session memory;
        # send only the new message
        return build_minimal_with_session_id(message, session.cli_session_id)
    
    # 3. Knowledge base is always ours, always included if relevant
    kb_context = retrieve_kb_chunks(message, session.kb_scope)
    
    return assemble(message, platform_context, kb_context)
```

---

## What We Store vs What the Agent Stores

| Data | Our DB (always) | Agent's storage |
|---|---|---|
| Chat messages | ✓ | OpenClaw also caches transcripts; Hermes too |
| User profile | ✓ (canonical) | Hermes mirrors in USER.md |
| Project metadata | ✓ | OpenClaw workspace dir |
| Knowledge base | ✓ (canonical) | OpenClaw memory-wiki can mirror |
| Long-term semantic memory | ✓ (when no agent provides it) | OpenClaw MEMORY.md, Hermes MEMORY.md |
| Background consolidation state | ✗ | OpenClaw dreams, Hermes nudges |
| Session resume tokens | ✓ (just the pointer) | CLI agents store full session state |

**Rule of thumb:** Our DB is the **source of truth for the user's data**. Agent storage is an **optimization / scratchpad** that gets rebuilt or synced from our DB.

---

## Sync Strategy: Keeping Agent Memory Aligned With Ours

When an agent has its own memory, we have two choices:

### Sync-on-Demand (preferred for stateless agents)

For Claude/Codex API (stateless): no sync needed. We send everything.

### Periodic Sync (for OpenClaw / Hermes)

Background job:
1. Take our canonical user profile, KB updates, project notes
2. Render them into the agent's expected format (MEMORY.md, USER.md, workspace files)
3. Write to the agent's storage
4. Agent uses them on next invocation

This keeps the agent's memory **a derived view** of our DB. If user deletes a memory in our UI, next sync removes it from the agent's MEMORY.md too.

### User-Visible Memory Surface

```
┌─────────────────────────────────────────────────────┐
│  Memory                                  [⚙]        │
│                                                     │
│  Profile                                            │
│   • Prefers TypeScript over Python                  │
│   • Works on a fintech SaaS                  [🗑]   │
│   • Codes in Cursor                          [🗑]   │
│                                                     │
│  Project: payments-api                              │
│   • Uses Vitest for tests                    [🗑]   │
│   • Postgres with Prisma ORM                 [🗑]   │
│   • Auth via Clerk                           [🗑]   │
│                                                     │
│  Recent memories                                    │
│   • Discussed retry logic for webhooks       [🗑]   │
│   • Reviewed migration to Stripe v3          [🗑]   │
│                                                     │
│  Knowledge base                                     │
│   • 14 documents, 87 chunks            [Browse]     │
│                                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │ ⓘ Memory shown here is canonical. Agents     │  │
│  │   like OpenClaw and Hermes get a copy on each │  │
│  │   conversation. Deletes propagate.            │  │
│  └───────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

**One UI for memory regardless of agent.** This was a key requirement: users see and control memory in one place. The agent-specific storage is hidden plumbing.

---

## Knowledge Base: The Karpathy-Gist Layer

Inspired by Cabinet's approach but cleaner. The KB is shared across all three pillars and all agents.

```
┌────────────────────────────────────────────────┐
│  KNOWLEDGE BASE                                │
│                                                │
│  • User-curated docs (paste, upload, write)    │
│  • Agent-generated docs (from chats / tasks)   │
│  • Markdown + frontmatter (gray-matter)        │
│  • Embedded into pgvector                      │
│  • Project-scoped or global                    │
│                                                │
│  Storage:  Postgres (text + metadata)          │
│            + pgvector (embeddings)             │
│            + S3/blob (large files)             │
│                                                │
│  Access:   All pillars (chat, tasks, projects) │
│            All agents (via context injection   │
│            or, for OpenClaw, sync to memory-   │
│            wiki plugin)                        │
└────────────────────────────────────────────────┘
```

**KB write triggers:**
- User pastes/uploads
- Agent finishes a task with a "save to KB" intent
- After a chat, if user clicks "save this insight"
- Background extraction (optional, opt-in)

**KB read triggers:**
- Every "with memory" turn does a KB similarity search alongside Tier 2
- Agents can call a `kb_search` tool explicitly
- Project-scoped tasks always include relevant KB chunks

---

## Decision Matrix: When To Use Which Agent

This guides the UI/UX of agent selection:

| User wants... | Best agent | Why |
|---|---|---|
| Quick chat, no memory needed | Claude API + memory off | Fastest, cheapest |
| Personal assistant style | Hermes | Bounded curated memory, quick recall |
| Long project work with consolidation | OpenClaw | Auto-dreams, workspace memory |
| Pure code task | Codex API + project KB | Direct, fast, KB injects relevant code |
| Continuing a CLI coding session | Claude Code | Session resume = free continuity |
| Conversational + occasional task | Claude API + our 3-tier | We control everything, consistent UX |
| Multi-agent project | OpenClaw or Hermes | Their plugin systems can host sub-agents |

---

## Open Design Questions

1. **Switching agents mid-conversation:** What happens if a user starts a chat with Claude and switches to OpenClaw partway? We'd need to "hand off" memory — possibly by having Claude's accumulated context written into a synthesized MEMORY.md for OpenClaw to bootstrap from.

2. **Per-agent memory cost accounting:** OpenClaw's auto-dream costs LLM tokens (its own dreaming subagent). We need to surface this cost to the user, since it's not in their normal turn count.

3. **Agent-generated memory we didn't ask for:** OpenClaw will write to MEMORY.md without our involvement. Do we mirror it back into our DB? How do we expose those memories in our UI? (Probably: yes, mirror via filesystem watcher; show with an "auto-saved by agent" tag.)

4. **Knowledge base format wars:** OpenClaw expects markdown in workspace. Hermes wants it in `~/.hermes/skills/`. Cabinet uses gray-matter frontmatter. We need a canonical format and per-agent renderers.

5. **Memory deletion across layers:** When user deletes a memory, we delete from our DB. Do we trigger an immediate sync to wipe it from OpenClaw's MEMORY.md? Or wait for next session? Probably immediate, for trust.

6. **Privacy modes per agent:** "No memory" mode is easy for Claude API (don't send anything extra). For OpenClaw, we'd have to either (a) skip writing to MEMORY.md, or (b) use a temporary workspace. Need design for this.

---

## Summary: The Three-Layer Mental Model

```
┌──────────────────────────────────────────────────────────┐
│  LAYER 1: PILLARS                                        │
│  What the user is doing                                  │
│                                                          │
│  Orchestration | Chat | Chat-with-orchestration          │
└──────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│  LAYER 2: PLATFORM MEMORY (always ours)                  │
│  Canonical store, user-controlled                        │
│                                                          │
│  Chat history | User profile | Project memory | KB       │
│  Conditional memory modes (off / on / project)           │
└──────────────────────────────────────────────────────────┘
                          │
                          ▼
┌──────────────────────────────────────────────────────────┐
│  LAYER 3: AGENT MEMORY (depends on pick)                 │
│  Agent-specific optimization, derived from layer 2       │
│                                                          │
│  Claude API : nothing                                    │
│  Codex API  : nothing                                    │
│  Claude Code: CLI session                                │
│  OpenClaw   : workspace MEMORY.md + auto-dream           │
│  Hermes     : MEMORY.md + USER.md + reflection           │
└──────────────────────────────────────────────────────────┘
```

**Infrastructure is the same; prompt-building strategy varies.**

We have:
- One Postgres (with pgvector)
- One chat UI
- One memory UI
- One KB
- One conditional-memory model

What changes per agent is **only the assembly logic in `build_prompt`** — which decides how much of our platform memory to send, based on what the agent already provides itself.

This keeps us simple, scalable, and lets us add new agents without rewriting infrastructure each time.
