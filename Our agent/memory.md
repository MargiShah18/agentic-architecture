# Memory Architecture — Our Agent

What we want to build for memory in our system, based on analysis of Multica and Cabinet's approaches and their limitations.

---

## Our Requirements

1. **Chat like ChatGPT** — conversational memory within a session
2. **Orchestration like Multica** — task management, agent coordination
3. **Personalized knowledge base** — real memory the system remembers about the user
4. **Token-efficient** — can't dump everything into every prompt
5. **Scales over time** — memory should grow without degrading performance
6. **Fast** — retrieval shouldn't slow down responses
7. **Easy for the user** — they shouldn't have to manage their own memory
8. **Conditional memory** — user controls when memory is on/off per chat

---

## Why Neither Multica Nor Cabinet Works Alone

### Multica's Problems

- Memory is a black box — just an opaque `session_id` pointing to the CLI's internal state
- No cross-session memory — new chat session = agent knows nothing from before
- No personalization — can't learn user preferences or domain knowledge over time
- CLI vendor lock-in — memory quality depends entirely on Claude Code / Codex
- Messages in PostgreSQL are for the UI only — the agent can never search or access them

### Cabinet's Problems

- Token bomb — dumps full memory files into every prompt, wastes thousands of tokens
- No relevance filtering — all 20 context entries go in even if only 1 matters
- Hard scaling ceiling — `context.md` caps at ~20 sections, old knowledge is lost forever
- Fragile — depends on the model outputting a correctly formatted `memory` block
- No semantic search — can't find specific past knowledge without grepping files
- Each run is isolated — no session continuity, fresh prompt from scratch every time

---

## Side Note: Why Is Multica So Cheap Despite PostgreSQL + Memory?

This is a real question worth answering because it shapes our architecture decisions.

**Multica's PostgreSQL is for storage, not for the LLM.**

When Multica runs an agent task, here's what it actually sends to the model:

```
What Multica sends to the LLM input:
┌──────────────────────────────┐
│  "Fix the login bug"         │  ~10 tokens
└──────────────────────────────┘

What Multica has stored in PostgreSQL:
┌──────────────────────────────┐
│  5,000 chat messages         │
│  200 task records            │
│  500 task execution logs     │
│  All workspaces, agents, etc │
│                              │  ← none of this goes to the LLM
└──────────────────────────────┘
```

The "memory" the agent uses comes from somewhere else entirely: the **CLI's local session store** on the daemon machine.

```
Multica server (cloud)              Daemon machine (user's local)
┌──────────────────┐                ┌────────────────────────────┐
│                  │                │                            │
│  PostgreSQL      │  sends only:   │  Claude Code CLI           │
│  - messages      │  • task input  │  ┌──────────────────────┐  │
│  - tasks         │  • session_id  │  │ Internal session DB  │  │
│  - session_id    │ ─────────────► │  │ "abc-123" =          │  │
│    "abc-123"     │                │  │   { full convo,      │  │
│                  │                │  │     tool history,    │  │
│                  │                │  │     code context }   │  │
│                  │                │  └──────────────────────┘  │
└──────────────────┘                └────────────────────────────┘

Multica controls ~10 tokens.        Claude Code restores its own state
                                    from local cache. That cost (if any)
                                    is on the user's Anthropic bill, not
                                    Multica's.
```

### The Three Costs to Separate

| Cost | What it is | Who pays | Multica | Cabinet | Ours |
|---|---|---|---|---|---|
| **Infrastructure** | DB, servers, WebSocket, daemon | Platform | $$ | $ | $$ |
| **LLM input tokens (controlled by us)** | Tokens our system sends | Platform/user | $ | $$$ | $$ |
| **LLM input tokens (controlled by CLI)** | Tokens the agent CLI sends from its own session | User's CLI account | n/a | n/a | n/a |
| **Memory processing** | Embeddings, fact extraction | Platform | $0 | $0 | $ |

Multica is "cheap" because:
1. **Per-turn LLM input it controls is tiny** (only the latest user message)
2. **No embedding/extraction overhead** (no semantic memory layer)
3. **Storing rows in PostgreSQL is essentially free** compared to LLM token cost — even at 5,000 messages, that's pennies of storage vs. what one expensive prompt costs

The trick is that Multica shifted the "memory tax" onto the CLI. The agent still has memory (it's actually quite good within a session), but Multica isn't paying tokens for it — Claude Code is loading its own cached session.

### Our System Is Different

We *want* memory that crosses sessions, persists user preferences, and learns over time. That requires us to:
1. Store embeddings ourselves (small ongoing cost)
2. Run fact extraction (small LLM cost in background)
3. Inject retrieved memory into prompts ourselves (more input tokens)

So our token cost is naturally higher than Multica's — but lower than Cabinet's because we retrieve only what's relevant. **Conditional memory (next section) lets users opt down to "Multica-cheap" mode when they don't need full memory.**

---

## Our Architecture: Three-Tier Memory

```
┌─────────────────────────────────────────────────────┐
│                    TIER 1: HOT                       │
│              Session / Conversation                  │
│                                                      │
│  PostgreSQL: messages, session state                 │
│  Sliding window of recent messages sent to model     │
│                                                      │
│  Token cost: Fixed window (e.g., last 20 messages)   │
│  Latency: ~0ms (already in memory/DB)                │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│                    TIER 2: WARM                       │
│           Semantic Memory (Vector Store)              │
│                                                      │
│  pgvector in PostgreSQL: embeddings of past          │
│  conversations, user preferences, decisions,         │
│  knowledge base chunks                               │
│                                                      │
│  Retrieved via similarity search — only relevant     │
│  memories are pulled into the prompt                 │
│                                                      │
│  Token cost: Only what's relevant (3-5 chunks)       │
│  Latency: ~50-100ms (vector similarity query)        │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│                    TIER 3: COLD                       │
│           Structured Facts / User Profile            │
│                                                      │
│  PostgreSQL JSONB: extracted facts, preferences,     │
│  user profile, entities the system has learned       │
│                                                      │
│  Small, always included in system prompt             │
│  Updated by a background extraction step             │
│                                                      │
│  Token cost: Tiny (~200-500 tokens, always present)  │
│  Latency: ~0ms (single row read)                     │
└─────────────────────────────────────────────────────┘
```

---

## How It Works: Request Flow

### When user sends a message:

1. **Tier 1 (Hot):** Load the last N messages from the current session (sliding window). This is the ChatGPT-like conversational memory. All messages stored in PostgreSQL, but only a window sent to the model.

2. **Tier 3 (Cold):** Load the user's profile/facts — always injected into the system prompt. Things like "User prefers concise answers," "User works at a fintech company," "User's project uses Next.js + PostgreSQL." Tiny token cost, massive personalization value.

3. **Tier 2 (Warm):** Embed the current query, run similarity search against past conversation chunks and knowledge base. Pull in the top 3-5 most relevant memories. The system "remembers" things from weeks ago without burning tokens on everything.

### After the model responds:

4. **Background job:** Extract any new facts/preferences from the conversation and upsert into Tier 3. Embed the conversation turn and store in Tier 2.

---

## Conditional Memory — User Controls What Gets Remembered

Not every conversation needs the full memory system. A quick "convert this JSON to YAML" doesn't deserve the same memory treatment as a deep project discussion. Memory has cost (tokens, latency, processing) so we let the user choose per chat.

### Three Memory Modes

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│  💬 No Memory          (fastest, cheapest)           │
│  Just this conversation. Nothing saved,              │
│  nothing retrieved. Like a fresh ChatGPT session.    │
│                                                      │
│  Tier 1: Sliding window only (current session)       │
│  Tier 2: OFF                                         │
│  Tier 3: OFF                                         │
│  Background jobs: None                               │
│  Token cost: ~2,200                                  │
│                                                      │
├──────────────────────────────────────────────────────┤
│                                                      │
│  🧠 With Memory        (default for most chats)      │
│  Remembers past context. Learns from this chat.      │
│  Retrieves relevant past memories.                   │
│                                                      │
│  Tier 1: Sliding window                              │
│  Tier 2: ON (retrieve + store)                       │
│  Tier 3: ON (read profile + extract new facts)       │
│  Background jobs: Embed + extract                    │
│  Token cost: ~4,200                                  │
│                                                      │
├──────────────────────────────────────────────────────┤
│                                                      │
│  📌 Project Memory     (for ongoing work)            │
│  Scoped to a specific project/workspace.             │
│  Deep context about this project specifically.       │
│                                                      │
│  Tier 1: Sliding window                              │
│  Tier 2: ON but filtered to project scope            │
│  Tier 3: ON (project-specific facts)                 │
│  Background jobs: Embed + extract (project-tagged)   │
│  Token cost: ~4,200                                  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### UX: Simple Toggle on the Chat

```
┌─────────────────────────────────────────┐
│  New Chat                          [⚙]  │
│                                         │
│  Memory: [🧠 On ▾]                      │
│          ┌──────────────┐               │
│          │ 💬 Off       │               │
│          │ 🧠 On        │  ← default    │
│          │ 📌 Project ▸ │               │
│          └──────────────┘               │
│                                         │
│  Type your message...                   │
└─────────────────────────────────────────┘
```

Don't expose "tiers" or "embeddings" in the UI. Just a toggle.

### What Gets Stored in Each Mode

| | Messages in DB | Embeddings (Tier 2) | Facts (Tier 3) | Retrievals at query time |
|---|---|---|---|---|
| **No Memory** | ✓ (audit only) | ✗ | ✗ | ✗ |
| **With Memory** | ✓ | ✓ | ✓ | ✓ |
| **Project Memory** | ✓ | ✓ (tagged) | ✓ (tagged) | ✓ (filtered) |

Messages are still stored in "No Memory" mode for audit/billing/UI purposes — but they're never embedded or used for retrieval.

### Tasks Use the Same Modes — But With Different Defaults

Important framing: **memory and orchestration are different problems.** Multica's "no memory across sessions" approach is actually *correct* for pure task execution. Tasks are discrete units of work and memory often hurts them more than it helps:

- Context pollution from old runs
- Stale assumptions ("last time you said it was MySQL")
- Non-deterministic outputs for the same task
- Harder to debug failures
- Wasted tokens for self-contained work

So our defaults reflect this:

```
┌─────────────────────────────────────────────────────┐
│  CHAT       →  Default: 🧠 With Memory              │
│                (continuity & personalization)       │
│                                                     │
│  TASK       →  Default: 💬 No Memory                │
│                (predictable, debuggable, cheap)     │
│                                                     │
│  PROJECT    →  Default: 📌 Project Memory           │
│                (scoped, relevant only)              │
└─────────────────────────────────────────────────────┘
```

Examples per mode:

- **No Memory task** (default): "Convert this JSON to YAML" — one-off, no learning needed. Behaves like Multica.
- **With Memory task** (opt-in): "Refactor my auth code" — should remember my codebase preferences across runs.
- **Project Memory task** (opt-in via project): "Add tests to the payments module" — scoped to that project's conventions and history.

This way our task execution is as cheap and predictable as Multica's by default, and only adds memory cost when the user explicitly wants cross-task learning.

### Why Conditional Memory Solves Real Drawbacks

| Drawback | How conditional memory helps |
|---|---|
| **Cost per turn** | "No Memory" mode = zero memory cost. Quick tasks don't pay for it. |
| **Wrong memory retrieval** | If task is unrelated to past work, user turns memory off — no risk of polluted context |
| **Background processing delay** | "No Memory" = no background jobs = no delay |
| **Token waste** | Quick tasks use ~2,200 tokens instead of ~4,200 |
| **Privacy control** | "I don't want this conversation saved" = memory off |
| **Debugging** | First debug question is "was memory on?" — narrows the problem fast |

### Schema Addition

```sql
ALTER TABLE chat_session
  ADD COLUMN memory_mode TEXT NOT NULL DEFAULT 'on'
    CHECK (memory_mode IN ('off', 'on', 'project'));

ALTER TABLE chat_session
  ADD COLUMN project_id UUID REFERENCES project(id);
  -- NULL unless memory_mode = 'project'

-- Same for tasks
ALTER TABLE agent_task_queue
  ADD COLUMN memory_mode TEXT NOT NULL DEFAULT 'on'
    CHECK (memory_mode IN ('off', 'on', 'project'));

ALTER TABLE agent_task_queue
  ADD COLUMN project_id UUID REFERENCES project(id);
```

### Prompt Building Logic

```
if session.memory_mode == 'off':
    context = build_tier1_only(session)
    # Just recent messages, nothing else
    
elif session.memory_mode == 'on':
    context = build_all_tiers(session, user)
    # Full memory system
    
elif session.memory_mode == 'project':
    context = build_all_tiers(
        session,
        user,
        project_filter=session.project_id
    )
    # Memory scoped to this project
```

### Background Job Logic

```
if session.memory_mode == 'off':
    return  # don't embed, don't extract facts

# Otherwise, embed the turn and extract facts
embed_and_store(turn, project_id=session.project_id)
extract_facts(turn, user_id, project_id=session.project_id)
```

### Where Multica and Cabinet Sit in This Model

- **Multica** is essentially **always in "No Memory" mode across sessions** but with strong within-session memory via the CLI's session pointer.
- **Cabinet** is **always in "With Memory" mode** with no way to turn it off — every heartbeat dumps everything.
- **Our system** gives the user the choice, which is what neither of them does.

---

## Tier 1: Hot Memory (Session)

**Purpose:** Conversational continuity within a chat session.

**What it stores:**
- Every user message and assistant reply (like Multica's `chat_message` table)
- Session metadata (timestamps, status, agent assignment)

**What gets sent to the model:**
- Sliding window — last N messages (e.g., 10-20)
- NOT the entire history (that's Cabinet's mistake)
- NOT just the latest message (that's Multica's limitation)

**Schema (PostgreSQL):**

```sql
CREATE TABLE chat_session (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES "user"(id),
    title TEXT NOT NULL DEFAULT '',
    status TEXT NOT NULL DEFAULT 'active',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE chat_message (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id UUID NOT NULL REFERENCES chat_session(id),
    role TEXT NOT NULL CHECK (role IN ('user', 'assistant', 'system')),
    content TEXT NOT NULL,
    token_count INTEGER,  -- Track tokens per message for budget control
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Token budget:** ~2,000 tokens (fixed regardless of conversation length)

---

## Tier 2: Warm Memory (Semantic / Vector)

**Purpose:** Long-term recall of relevant past knowledge.

**What it stores:**
- Embeddings of past conversation chunks (chunked at ~256-512 tokens)
- Embeddings of knowledge base documents/pages
- Embeddings of agent decisions and learnings (Cabinet's good idea, but made searchable)

**How retrieval works:**
1. Embed the user's current message
2. Query pgvector for the top 3-5 most similar chunks
3. Inject those chunks into the prompt as "relevant context"

**Schema (PostgreSQL + pgvector):**

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE memory_chunk (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES "user"(id),
    source_type TEXT NOT NULL CHECK (source_type IN (
        'conversation', 'knowledge_base', 'decision', 'learning'
    )),
    source_id TEXT,              -- Conversation ID, KB page path, etc.
    content TEXT NOT NULL,       -- The actual text chunk
    embedding vector(1536),      -- text-embedding-3-small output
    token_count INTEGER,
    metadata JSONB DEFAULT '{}', -- Flexible: agent_slug, tags, timestamps
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_memory_chunk_embedding
    ON memory_chunk USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 100);

CREATE INDEX idx_memory_chunk_user ON memory_chunk(user_id);
CREATE INDEX idx_memory_chunk_source ON memory_chunk(source_type, user_id);
```

**Retrieval query:**

```sql
SELECT content, source_type, metadata, created_at,
       1 - (embedding <=> $1) AS similarity
FROM memory_chunk
WHERE user_id = $2
ORDER BY embedding <=> $1
LIMIT 5;
```

**Token budget:** ~1,500 tokens (only the most relevant chunks)

---

## Tier 3: Cold Memory (User Profile / Facts)

**Purpose:** Persistent personalization that's always present.

**What it stores:**
- User preferences ("prefers concise answers", "uses dark mode")
- Domain context ("works at a fintech company", "building a SaaS app")
- Tech stack ("Next.js, PostgreSQL, TypeScript")
- Behavioral patterns ("usually asks follow-up questions about deployment")
- Key entities (project names, team members, frequently referenced concepts)

**How it's built:**
- After each conversation, a cheap background LLM call extracts facts
- Facts are upserted (new facts added, conflicting facts updated)
- Stored as JSONB for fast, flexible access

**Schema (PostgreSQL):**

```sql
CREATE TABLE user_profile (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES "user"(id) UNIQUE,
    facts JSONB NOT NULL DEFAULT '[]',
    -- Example facts array:
    -- [
    --   {"category": "preference", "fact": "Prefers concise answers", "confidence": 0.9, "updated_at": "..."},
    --   {"category": "tech_stack", "fact": "Uses Next.js + PostgreSQL", "confidence": 0.95, "updated_at": "..."},
    --   {"category": "domain", "fact": "Building a fintech SaaS", "confidence": 0.85, "updated_at": "..."}
    -- ]
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**How it's injected:**

```
System prompt:
"You are an AI assistant. Here's what you know about this user:
- Prefers concise answers
- Works at a fintech company
- Tech stack: Next.js, PostgreSQL, TypeScript
- Currently building a multi-agent orchestration system"
```

**Token budget:** ~200-500 tokens (always present, never grows large)

---

## Token Budget Per Request

```
System prompt + user profile (Tier 3):    ~500 tokens
Recent messages (Tier 1, last 10):       ~2,000 tokens
Retrieved memories (Tier 2, top 5):      ~1,500 tokens
Current user message:                      ~200 tokens
                                    ─────────────────
Total context:                           ~4,200 tokens
```

Compare:
- **Cabinet approach:** 10,000-20,000+ tokens (dumps everything)
- **Multica approach:** ~200 tokens (no persistent memory at all)
- **Our approach:** ~4,200 tokens (relevant memory only)

---

## Background Processing Pipeline

After each conversation turn:

```
User sends message
        │
        ▼
   Build prompt (Tier 1 + 2 + 3)
        │
        ▼
   Get model response
        │
        ├──► Return response to user immediately
        │
        ▼  (async / background)
   ┌─────────────────────────────┐
   │  1. Chunk the conversation  │
   │     turn (~256-512 tokens)  │
   │                             │
   │  2. Embed chunks            │
   │     (text-embedding-3-small)│
   │                             │
   │  3. Store in memory_chunk   │
   │     table (Tier 2)          │
   │                             │
   │  4. Extract facts from      │
   │     conversation (cheap     │
   │     LLM call)               │
   │                             │
   │  5. Upsert into user_profile│
   │     table (Tier 3)          │
   └─────────────────────────────┘
```

None of this blocks the user. Response goes back immediately; memory is built in the background.

---

## Tech Stack

| Component | Technology | Why |
|-----------|-----------|-----|
| Database | PostgreSQL + pgvector | Single DB for everything — messages, embeddings, facts, tasks. Multica already proves PostgreSQL works for orchestration. pgvector avoids needing a separate vector DB. |
| Embeddings | OpenAI `text-embedding-3-small` (or local alternative) | Fast, cheap, 1536 dimensions. Good enough for memory retrieval. |
| Fact extraction | Lightweight LLM call (GPT-4o-mini or similar) | Runs async after each turn. Small prompt, small output, cheap. |
| Session management | PostgreSQL (like Multica) | Full message history in DB, sliding window to model. |
| Task queue | PostgreSQL (like Multica's `agent_task_queue`) | Background jobs for embedding + fact extraction. |
| Caching | Application-level (TanStack Query or similar) | For frontend; no Redis needed initially. |

---

## Scaling Strategy

| Time | Memory size | Strategy |
|------|-------------|----------|
| Day 1 | Hundreds of chunks | pgvector with flat index, no optimization needed |
| Month 3 | Tens of thousands | Switch to IVFFlat index, partition by user_id |
| Month 12 | Millions | Consider HNSW index, chunk expiry/compaction, tiered storage |
| Year 2+ | Tens of millions | Shard by user, consider dedicated vector DB (Qdrant/Weaviate) alongside PostgreSQL |

pgvector gets you very far before you need to think about specialized infrastructure. Start simple, optimize when you have data showing where the bottlenecks are.

---

## What We Take From Each System

| Concept | From | How we use it |
|---------|------|---------------|
| PostgreSQL for messages + tasks | Multica | Tier 1 — durable conversation log + orchestration |
| Transactional safety for session state | Multica | Atomic updates to prevent race conditions |
| Auto-retry with context preservation | Multica | Task retry inherits memory context |
| Persistent agent memory (context, decisions, learnings) | Cabinet | Tier 2 — but vectorized and searchable, not flat files |
| Structured output parsing for memory | Cabinet | Background fact extraction (Tier 3) |
| Memory trimming / compaction | Cabinet | Chunk expiry + fact consolidation over time |

---

## Key Design Principles

1. **Never dump everything** — Always retrieve only what's relevant (unlike Cabinet)
2. **Never forget everything** — Always carry persistent context (unlike Multica)
3. **Memory building is async** — Never block the user response for memory operations
4. **Facts are tiny, always present** — User profile in every prompt at minimal token cost
5. **Single database** — PostgreSQL + pgvector for everything, no separate vector DB initially
6. **Track token usage** — Every message and chunk should know its token count for budget control
7. **Memory is per-user** — Vector search is always scoped to the user's own memories
