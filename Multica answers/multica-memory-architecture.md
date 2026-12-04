# Multica Memory Architecture

How Multica manages memory, persistence, and conversation continuity for its AI agents.

---

## Overview

Multica does **not** implement a standalone cognitive memory system (no embeddings, no vector search, no episodic/semantic memory classification). Instead, it relies on **relational persistence in PostgreSQL** combined with **opaque agent-session resume pointers** to give agents conversational continuity across turns and task runs.

Memory in Multica = **chat messages stored in Postgres** + **session IDs that let the underlying CLI (Claude Code, Codex, etc.) resume where it left off**.

---

## PostgreSQL as the Memory Store

All persistent state lives in a PostgreSQL database. The Docker/CI images use a **pgvector-capable Postgres image** for future compatibility, but the application schema currently **does not use pgvector**. The only extension enabled is `pgcrypto` (for `gen_random_uuid()`).

```sql
-- From 001_init.up.sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
```

There is no `tsvector`, `embedding`, or semantic indexing anywhere in the codebase today.

---

## Core Memory Tables

### 1. `chat_session` — Conversation Threads

Each chat between a user and an agent is a `chat_session`. This table is the **primary memory anchor** — it holds the resume pointers (`session_id`, `work_dir`) that let the underlying agent CLI continue a conversation.

```sql
-- From 033_chat.up.sql
CREATE TABLE chat_session (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id UUID NOT NULL REFERENCES workspace(id),
    agent_id UUID NOT NULL REFERENCES agent(id),
    creator_id UUID NOT NULL REFERENCES "user"(id),
    title TEXT NOT NULL DEFAULT '',
    session_id TEXT,          -- Resume pointer: agent CLI session ID
    work_dir TEXT,            -- Resume pointer: working directory
    status TEXT NOT NULL DEFAULT 'active',  -- 'active' or 'archived'
    unread_since TIMESTAMPTZ, -- First unread assistant message timestamp
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

The `session_id` and `work_dir` fields are the key to Multica's memory model. They are opaque strings that the agent CLI (e.g., Claude Code) uses to resume a prior conversation — without them, each message would start a brand-new session and lose all prior context.

### 2. `chat_message` — Individual Messages

Every user message and assistant reply is stored as a row:

```sql
-- From 033_chat.up.sql
CREATE TABLE chat_message (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chat_session_id UUID NOT NULL REFERENCES chat_session(id),
    role TEXT NOT NULL CHECK (role IN ('user', 'assistant')),
    content TEXT NOT NULL,
    task_id UUID,  -- Links assistant replies to the task that produced them
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Messages are ordered by `created_at` and retrieved in full for a session — there is no pagination, summarization, or truncation at the DB level.

### 3. `task_message` — Granular Execution Logs

While a task runs, every tool call, text output, and error is streamed as a `task_message`. This is more granular than the final assistant bubble and serves as a detailed audit trail.

```sql
-- From 026_task_messages.up.sql
CREATE TABLE task_message (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id UUID NOT NULL REFERENCES agent_task_queue(id),
    seq INTEGER NOT NULL,        -- Ordering within the task
    type TEXT NOT NULL,           -- "text", "tool_use", "tool_result", "error"
    tool TEXT,                    -- Tool name (for tool_use/tool_result)
    content TEXT,                 -- Text content
    input JSONB,                 -- Tool input (tool_use only)
    output TEXT,                 -- Tool output (tool_result only)
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### 4. `agent_task_queue` — Task Execution with Resume Context

Every agent action (issue work or chat reply) is a task. Tasks carry their own session context for resume and retry:

```sql
-- Key memory-relevant columns on agent_task_queue:
session_id TEXT,           -- Agent CLI session ID recorded on completion
work_dir TEXT,             -- Working directory used during execution
context JSONB,             -- Snapshot copied on retry (003_task_context.up.sql)
attempt INT DEFAULT 1,     -- Current attempt number
max_attempts INT DEFAULT 2, -- Auto-retry budget
parent_task_id UUID,       -- Back-pointer for retry chains
failure_reason TEXT,       -- Coarse classifier for auto-retry decisions
```

### 5. `workspace.context` — Workspace-Level Context

A free-text field for workspace-wide context that agents can reference:

```sql
-- From 006_workspace_context.up.sql
ALTER TABLE workspace ADD COLUMN context TEXT;
```

---

## How the Resume Pointer Works

The resume pointer (`session_id` + `work_dir`) is the most important piece of Multica's memory design. Here's the full lifecycle:

### Step 1: Task Claimed → Load Prior Session

When a daemon claims a task, the server looks up the prior session to pass back:

**For issue tasks:** The server calls `GetLastTaskSession` to find the most recent completed task with a `session_id` for this (agent, issue) pair.

**For chat tasks:** The server first checks `chat_session.session_id`, then falls back to `GetLastChatTaskSession` (the most recent task that recorded a `session_id`):

```go
// From daemon.go — loading chat resume context
if cs.SessionID.Valid {
    resp.PriorSessionID = cs.SessionID.String
}
if resp.PriorSessionID == "" {
    if prior, err := h.Queries.GetLastChatTaskSession(r.Context(), cs.ID); err == nil {
        resp.PriorSessionID = prior.SessionID.String
    }
}
```

The fallback is critical — even a **failed** task may have established a real agent session before failing, and resuming there preserves conversation memory that would otherwise be lost.

### Step 2: Task Completes → Save Session

When a task completes, `CompleteTask` runs in a **single transaction** that atomically:
1. Marks the task as completed with the `session_id` and `work_dir`
2. Updates the `chat_session` resume pointer via COALESCE (so NULL inputs don't wipe existing values)

```sql
-- From chat.sql
UPDATE chat_session
SET session_id = COALESCE(sqlc.narg('session_id'), session_id),
    work_dir = COALESCE(sqlc.narg('work_dir'), work_dir),
    updated_at = now()
WHERE id = sqlc.arg('id');
```

The transaction prevents a race where the next chat message could be claimed between the task completing and the session pointer updating — which would cause the new task to resume against a stale (or NULL) session.

### Step 3: Task Fails → Preserve Session Anyway

Even on failure, `FailTask` preserves the session pointer:

```go
// From task.go — FailTask also updates the resume pointer
if t.ChatSessionID.Valid {
    if err := qtx.UpdateChatSessionSession(ctx, db.UpdateChatSessionSessionParams{
        ID:        t.ChatSessionID,
        SessionID: pgtype.Text{String: sessionID, Valid: sessionID != ""},
        WorkDir:   pgtype.Text{String: workDir, Valid: workDir != ""},
    }); err != nil {
        return fmt.Errorf("update chat session resume pointer: %w", err)
    }
}
```

This ensures a single failed turn doesn't silently drop the entire conversation memory.

---

## What Gets Sent to the Agent

When a chat task is dispatched, the agent does **not** receive the full message history. Instead it receives:

1. **The latest user message only** — the server scans `ListChatMessages` and takes the last `role == "user"` entry
2. **The prior session ID** — so the CLI can resume the conversation with full context
3. **The working directory** — so the CLI can find its prior state on disk

```go
// From daemon.go — only the latest user message is sent
if msgs, err := h.Queries.ListChatMessages(r.Context(), cs.ID); err == nil {
    for i := len(msgs) - 1; i >= 0; i-- {
        if msgs[i].Role == "user" {
            resp.ChatMessage = msgs[i].Content
            break
        }
    }
}
```

The agent CLI itself (Claude Code, Codex, etc.) is responsible for maintaining the actual conversation context within its session. Multica just stores the pointer to that session.

---

## Auto-Retry and Memory Preservation

When infrastructure failures occur (daemon crash, runtime went offline, timeout), Multica can auto-retry:

```go
// Retryable reasons — infrastructure flakiness only, not agent errors
var retryableReasons = map[string]bool{
    "runtime_offline":  true,
    "runtime_recovery": true,
    "timeout":          true,
}
```

The retry child task inherits `session_id` and `work_dir` from the parent via `CreateRetryTask`, so the agent can resume the conversation even after an infrastructure failure.

---

## Execution Environment (File-Based Context)

For issue tasks, context is also written to the filesystem as markdown:

```go
// From context.go — writes .agent_context/issue_context.md
func writeContextFiles(workDir, provider string, ctx TaskContextForEnv) error {
    contextDir := filepath.Join(workDir, ".agent_context")
    content := renderIssueContext(provider, ctx)
    path := filepath.Join(contextDir, "issue_context.md")
    os.WriteFile(path, []byte(content), 0o644)
    // Skills are written to provider-specific paths
}
```

Skills are injected into provider-native locations:
- **Claude:** `.claude/skills/{name}/SKILL.md`
- **Codex:** Handled separately via codex-home
- **Copilot:** `.github/skills/{name}/SKILL.md`
- **Cursor:** `.cursor/skills/{name}/SKILL.md`
- And more for OpenCode, Pi, Kimi, etc.

---

## Client-Side Memory (UI Cache)

On the frontend, TanStack React Query provides an in-memory cache with aggressive `staleTime: Infinity`:

```typescript
// From queries.ts — all chat queries use staleTime: Infinity
export function chatMessagesOptions(sessionId: string) {
  return queryOptions({
    queryKey: chatKeys.messages(sessionId),
    queryFn: () => api.listChatMessages(sessionId),
    staleTime: Infinity,  // Never auto-refetch — rely on WS invalidation
  });
}
```

Cache invalidation is event-driven via WebSocket events (`chat:message`, `chat:done`, `task:message`, `task:completed`, `task:failed`). The `useRealtimeSync` hook processes these events and either:
- **Appends data directly** (e.g., `task:message` events are appended by `seq` to avoid refetch storms)
- **Invalidates queries** (triggers a fresh fetch from the server)

There is **no** Redis or external cache layer.

---

## Database Optimizations for Memory Access

Several indexes and partial indexes keep memory-related queries fast:

```sql
-- Chat message retrieval by session
CREATE INDEX idx_chat_message_session ON chat_message(chat_session_id, created_at);

-- Fast lookup of in-flight chat tasks
CREATE INDEX idx_agent_task_queue_chat_pending
  ON agent_task_queue (chat_session_id, created_at DESC)
  WHERE chat_session_id IS NOT NULL
    AND status IN ('queued', 'dispatched', 'running');

-- Task message ordering within a task
CREATE INDEX idx_task_message_task_id_seq ON task_message(task_id, seq);

-- Efficient daemon polling of pending tasks
CREATE INDEX idx_agent_task_queue_pending
  ON agent_task_queue(agent_id, priority DESC, created_at ASC)
  WHERE status IN ('queued', 'dispatched');
```

---

## Summary: What Multica's Memory Is and Isn't

| Aspect | Status |
|--------|--------|
| Chat message persistence | Postgres `chat_message` table |
| Conversation continuity | Opaque `session_id` + `work_dir` resume pointers |
| Execution audit trail | `task_message` table (tool calls, text, errors) |
| Workspace context | Free-text `workspace.context` column |
| Vector/semantic search | Not implemented (pgvector image used but not schema) |
| Embeddings | None |
| Memory classification (episodic, semantic, etc.) | None |
| Summarization / compression | None |
| External cache (Redis, etc.) | None |
| Client-side cache | TanStack React Query with WS-driven invalidation |

Multica's memory philosophy is pragmatic: let the underlying agent CLI (Claude Code, Codex, Copilot, etc.) own the actual conversation context, and use PostgreSQL to store messages and the session pointers needed to resume those CLI sessions across turns, failures, and retries.
