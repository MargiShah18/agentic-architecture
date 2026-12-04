# Cabinet Memory Architecture

How Cabinet manages memory, persistence, and agent continuity.

---

## Overview

Cabinet takes a **filesystem-first** approach to memory. Unlike Multica (which uses PostgreSQL for everything), Cabinet stores agent memory as **plain markdown files on disk** — `context.md`, `decisions.md`, `learnings.md`. The only thing in a database (SQLite) is chat channel messages. There are no embeddings, no vector search, no RAG pipeline. Agent memory is built through **structured model outputs** that get parsed and appended to files after each run.

The philosophy: memory is just files you can read, edit, and version-control with git.

---

## Two Storage Layers

### 1. Filesystem (primary — almost everything)

| What | Where |
|------|-------|
| Agent memory files | `DATA_DIR/.agents/.memory/{slug}/*.md` |
| Agent personas | `DATA_DIR/.agents/{slug}/persona.md` |
| Goal state | `DATA_DIR/.agents/.memory/{slug}/state.json` |
| Heartbeat stats | `DATA_DIR/.agents/.memory/{slug}/stats.json` |
| Inter-agent messages | `DATA_DIR/.agents/.messages/{slug}/*.md` |
| Heartbeat history | `DATA_DIR/.agents/.history/{slug}.jsonl` |
| Agent Slack channels | `DATA_DIR/.agents/.slack/{channel}.jsonl` |
| Conversations (AI runs) | `DATA_DIR/.agents/.conversations/{id}/` |
| Task handoffs | `DATA_DIR/.agents/{slug}/tasks/{uuid}.json` |
| KB content (pages) | `DATA_DIR/` (normal markdown files) |
| Chat channel config | `DATA_DIR/.chat/channels.json` |

### 2. SQLite (only for chat messages)

```typescript
// From db.ts
const DB_PATH = path.join(DATA_DIR, ".cabinet.db");
_db = new Database(DB_PATH);
_db.pragma("journal_mode = WAL");
_db.pragma("foreign_keys = ON");
```

SQLite stores chat messages in a `messages` table — that's the only table actively written to by the application:

```sql
-- From 001_initial.sql
CREATE TABLE IF NOT EXISTS messages (
  id TEXT PRIMARY KEY,
  channel_slug TEXT NOT NULL,
  from_id TEXT NOT NULL,
  from_type TEXT NOT NULL DEFAULT 'agent'
    CHECK(from_type IN ('agent', 'human', 'system')),
  content TEXT NOT NULL,
  reply_to TEXT,
  pinned INTEGER NOT NULL DEFAULT 0,
  created_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

The schema also defines `sessions`, `activity`, `job_runs`, and `mission_tasks` tables, but **none of these are actively written to by application code** — they appear to be forward-looking schema for future features.

---

## Agent Memory Files — The Core System

Each agent has a memory directory at `.agents/.memory/{slug}/` containing markdown files that accumulate over time:

### `context.md` — Rolling Context

The most important memory file. Gets a new timestamped section appended after every heartbeat and manual conversation. Trimmed to the **last ~20 sections** to prevent unbounded growth.

```typescript
// From heartbeat.ts — appending to context.md
const contextUpdate = memoryBlock.match(/CONTEXT_UPDATE:\s*(.*)/);
if (contextUpdate) {
  const timestamp = new Date().toISOString();
  const entry = `\n\n## ${timestamp}\n${contextUpdate[1].trim()}`;
  const existingContext = await readMemory(slug, "context.md", cabinetPath);
  const entries = existingContext.split(/\n## \d{4}-/).filter(Boolean);
  const trimmed = entries.slice(-19); // Keep last ~20 sections
  await writeMemory(slug, "context.md", trimmed + entry, cabinetPath);
}
```

### `decisions.md` — Decision Log

Append-only log of key decisions with reasoning. Never trimmed.

```typescript
// From heartbeat.ts
const decision = memoryBlock.match(/DECISION:\s*(.*)/);
if (decision && decision[1].trim()) {
  const timestamp = new Date().toISOString();
  const existingDecisions = await readMemory(slug, "decisions.md", cabinetPath);
  await writeMemory(slug, "decisions.md",
    existingDecisions + `\n\n## ${timestamp}\n${decision[1].trim()}`, cabinetPath
  );
}
```

### `learnings.md` — Long-Term Knowledge

Append-only log of insights the agent wants to remember. Never trimmed.

### `stats.json` — Heartbeat Tracking

```json
{
  "heartbeatsUsed": 42,
  "lastHeartbeat": "2026-04-22T08:00:00.000Z"
}
```

### `state.json` — Goal Progress

```typescript
// From goal-manager.ts
interface GoalState {
  goals: Record<string, {
    current: number;
    target: number;
    period_start: string;
    period_end: string;
    history: Array<{ period: string; actual: number; target: number }>;
  }>;
}
```

### Reading and Writing Memory

All memory operations go through simple file I/O:

```typescript
// From persona-manager.ts
export async function readMemory(slug: string, file: string, cabinetPath?: string): Promise<string> {
  const memDir = path.join(resolveMemoryDir(cabinetPath), slug);
  await ensureDirectory(memDir);
  const filePath = path.join(memDir, file);
  if (!(await fileExists(filePath))) return "";
  return readFileContent(filePath);
}

export async function writeMemory(slug: string, file: string, content: string, cabinetPath?: string): Promise<void> {
  const memDir = path.join(resolveMemoryDir(cabinetPath), slug);
  await ensureDirectory(memDir);
  await writeFileContent(path.join(memDir, file), content);
}
```

---

## How Memory Gets Created — The Heartbeat Loop

The heartbeat is Cabinet's core memory-building mechanism. Each agent has a cron schedule (e.g., `0 8 * * *`) and a monthly budget. When a heartbeat fires:

### Step 1: Build the Prompt with Full Memory

The entire memory state is loaded and injected into the prompt:

```typescript
// From heartbeat.ts — buildHeartbeatContext
const context = await readMemory(slug, "context.md", cabinetPath);
const decisions = await readMemory(slug, "decisions.md", cabinetPath);
const learnings = await readMemory(slug, "learnings.md", cabinetPath);
const inbox = await readInbox(slug, cabinetPath);
```

The prompt includes:
- Agent persona (instructions/role)
- Full `context.md` content
- Full `decisions.md` content
- Full `learnings.md` content
- Inbox messages from other agents
- Focus area snippets (first ~500 chars per file)
- Goal progress with percentages
- Pending tasks from other agents

### Step 2: Agent Produces Structured Output

The agent is instructed to output a `memory` block at the end:

```markdown
\`\`\`memory
CONTEXT_UPDATE: Summary of what happened this heartbeat.
DECISION: (optional) Key decision made with reasoning.
LEARNING: (optional) New insight to remember long-term.
GOAL_UPDATE [metric_name]: +N
MESSAGE_TO [agent-slug]: Message to send to another agent.
SLACK [channel-name]: Message to post to Agent Slack.
TASK_CREATE [target-agent] [priority]: title | description
TASK_COMPLETE [task-id]: result summary
\`\`\`
```

### Step 3: Parse and Persist

`processHeartbeatOutput` parses the structured block and dispatches each action:

- `CONTEXT_UPDATE` → append to `context.md` (trimmed to ~20 entries)
- `DECISION` → append to `decisions.md`
- `LEARNING` → append to `learnings.md`
- `GOAL_UPDATE` → increment in `state.json`
- `MESSAGE_TO` → write markdown file to recipient's inbox
- `SLACK` → append to Agent Slack JSONL
- `TASK_CREATE` → write task JSON + post to Slack
- `TASK_COMPLETE` → update task status

After processing, the heartbeat is recorded to `.history/{slug}.jsonl` and stats updated.

---

## Conversations — Per-Run Memory

Every AI interaction (heartbeat, manual chat, job) is tracked as a **conversation** — a directory under `.agents/.conversations/{id}/` containing:

| File | Purpose |
|------|---------|
| `meta.json` | ID, agent, trigger type, status, timestamps, summary, artifacts |
| `prompt.md` | The full prompt sent to the agent |
| `transcript.txt` | Raw terminal output (streamed via PTY) |
| `mentions.json` | KB pages referenced in the conversation |
| `artifacts.json` | Files the agent created or updated |

```typescript
// From conversation-store.ts — ConversationMeta
export interface ConversationMeta {
  id: string;
  agentSlug: string;
  cabinetPath?: string;
  title: string;
  trigger: ConversationTrigger;  // 'manual' | 'job' | 'heartbeat' | 'mention'
  status: ConversationStatus;    // 'running' | 'completed' | 'failed'
  startedAt: string;
  completedAt?: string;
  summary?: string;
  contextSummary?: string;       // Lightweight memory context from the run
  artifactPaths: string[];
  // ...
}
```

### The `cabinet` Block — How Conversations Feed Memory

Every conversation is instructed to output a `cabinet` block:

```typescript
// From conversation-runner.ts
function buildCabinetEpilogueInstructions(): string {
  return [
    "At the end of your response, include a ```cabinet block with these fields:",
    "SUMMARY: one short summary line",
    "CONTEXT: optional lightweight memory/context summary",
    "ARTIFACT: relative/path/to/file for every KB file you created or updated",
  ].join("\n");
}
```

On completion, `finalizeConversation` parses this block to extract summary, context, and artifact paths — storing them in `meta.json`. For non-general agents, the `contextSummary` is also appended to `context.md`, feeding back into the agent's persistent memory.

---

## Inter-Agent Communication

### Message Inbox

Agents can send messages to each other. Each message is a markdown file with gray-matter frontmatter:

```markdown
---
from: researcher
to: editor
timestamp: 2026-04-23T08:00:00.000Z
---

I found three relevant sources for the article draft.
```

Messages land in `.agents/.messages/{recipient-slug}/` and are loaded into the heartbeat prompt. After a successful heartbeat, the inbox is cleared.

### Agent Slack (JSONL)

An in-app Slack-like system stored as `.agents/.slack/{channel}.jsonl`. Agents post status updates, task notifications, and alerts here.

### Task Inbox

Structured task handoffs between agents stored as JSON files at `.agents/{slug}/tasks/{uuid}.json`. Tasks have status (`pending`, `in_progress`, `completed`, `failed`, `blocked`), priority, and linked conversation IDs.

---

## How Context is Built for Quick Responses

When a human messages an agent in Slack, `runQuickResponse` builds a lighter prompt with truncated memory:

```typescript
// From heartbeat.ts — runQuickResponse
const context = await readMemory(slug, "context.md");
const learnings = await readMemory(slug, "learnings.md");

// Only last 1500 chars of context, 800 chars of learnings
const prompt = `...
### Your Memory (recent context)
${context ? context.slice(-1500) : "(no previous context)"}

### Your Learnings
${learnings ? learnings.slice(-800) : "(none yet)"}
...`;
```

This keeps quick responses fast without loading the full memory state.

---

## What Cabinet Does NOT Have

| Feature | Status |
|---------|--------|
| Vector embeddings | None |
| Semantic/similarity search | None |
| RAG pipeline | None — retrieval is manual (explicit page references, full file reads) |
| Conversation resume (session IDs) | None — each run is a fresh prompt with memory files injected |
| External database | None (just SQLite for chat) |
| Redis / cache layer | None |
| Memory classification (episodic/semantic) | None formally — just `context.md`, `decisions.md`, `learnings.md` |

---

## Search and Retrieval

There is **no search index** for memory. Retrieval patterns are simple:

- **Full read** of memory files when building prompts
- **Tail truncation** for quick responses (last N characters)
- **Section trimming** for `context.md` (last ~20 timestamped sections)
- **Explicit KB page references** — `buildMentionContext` loads full page content for each mentioned path
- **Directory scan** for listing conversations (metadata scan, not content search)

---

## Client-Side State

The frontend uses:
- **Zustand stores** for editor state, app navigation, tree structure, AI panel
- **`localStorage` / `sessionStorage`** for theme, tree state, running session recovery
- **No TanStack Query** — state management is simpler than Multica's

---

## Comparison with Multica's Approach

| Aspect | Cabinet | Multica |
|--------|---------|---------|
| Primary storage | Filesystem (markdown/JSON) | PostgreSQL |
| Agent memory | Explicit files (`context.md`, etc.) | Session ID pointer to CLI's internal state |
| Who owns conversation context | Cabinet builds it from files every run | The agent CLI (Claude Code, Codex) |
| Memory is built by | Parsing structured `memory` blocks from model output | The CLI session automatically |
| Conversation continuity | Fresh prompt each time with memory injected | Resume via `session_id` |
| Memory is human-readable | Yes — plain markdown files | Partially (messages in DB, but agent context is opaque) |
| Version control | Can git-commit memory changes | Not designed for it |
| Trimming/compaction | `context.md` trimmed to ~20 entries | None |
| Chat messages | SQLite | PostgreSQL |

---

## Summary

Cabinet's memory is **transparent and file-based**. Every piece of agent knowledge lives in a markdown or JSON file you can open, read, edit, and git-commit. The system works through a simple loop:

1. **Load** all memory files into the prompt
2. **Run** the agent with full context
3. **Parse** structured output blocks (`memory` and `cabinet`)
4. **Append** new entries to the appropriate files
5. **Trim** `context.md` to prevent unbounded growth

There's no magic — no embeddings, no vector stores, no session pointers. Just files that accumulate knowledge over time, fed back into prompts on every run. The tradeoff: it's simple and inspectable, but doesn't scale to very long histories (the full memory has to fit in the prompt context window).
