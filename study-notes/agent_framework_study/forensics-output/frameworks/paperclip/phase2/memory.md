# Paperclip — Phase 2: Memory Orchestration

## Summary

Paperclip orchestrates **three complementary layers**: (1) **persisted run context** (`contextSnapshot` on `heartbeat_runs`), (2) **task- and agent-scoped session state** resolved via `task_sessions` / agent runtime + `AdapterSessionCodec`, and (3) **provider-native conversation state** for adapters with **confirmed native context management** (e.g. Claude/Codex), where Paperclip **disables threshold-based rotation** by default. **Context for the model** is assembled as **structured fields on `context` + `runtimeConfig` + env vars**, then rendered into **prompt sections** in adapters—not as an OpenAI `messages[]` array inside the server. **Eviction** is expressed as **session rotation with handoff markdown** (threshold-based), **wake payload truncation** (comment window), **normalized usage deltas** across runs in a session, and **stdout capture caps** in process utilities—not vector RAG in the core loop.

## Detailed Analysis

### Context assembly order (conceptual)

For a typical local CLI adapter (Claude), the **effective text prompt** order is explicit in code:

1. **Bootstrap template** (new session only) — `renderTemplate(bootstrapPromptTemplate, ...)` when not resuming (`claude-local/src/server/execute.ts` 405–418).
2. **Wake / resume delta** — `renderPaperclipWakePrompt` differentiates fresh wake vs resumed session (`405–418`, `419–421`).
3. **Session handoff** — `paperclipSessionHandoffMarkdown` injected when compaction rotates (`heartbeat.ts` 2707–2712; consumed in Claude `422–427`).
4. **Heartbeat / task prompt** — `renderTemplate(promptTemplate, ...)` unless replaced by resume-delta logic (`421`).
5. **System instructions file** — passed as **`--append-system-prompt-file`** (combined temp file with path directive) (`claude-local` 335–349, 447–448) — **parallel** to stdin prompt, not concatenated into the same string, but still part of **model-facing system context**.

Separately, the **harness** enriches `context` before adapters run:

- **`paperclipWake`** payload key / `PAPERCLIP_WAKE_PAYLOAD_JSON` env (`heartbeat.ts` 2399–2416; `buildClaudeRuntimeConfig` 180–205).
- **`paperclipWorkspace`**, `paperclipWorkspaces`, optional runtime service intents (`heartbeat.ts` 2656–2686).
- **Skills list** as `paperclipRuntimeSkills` in `runtimeConfig` (`heartbeat.ts` 2458–2462).

There is **no generic “chat history” buffer** in the server; history is either **inline in the wake payload** (recent comments), **fetched by the agent via API/skills**, or **inside the provider session** when resumed.

### Eviction policies

| Policy | Implementation |
|--------|----------------|
| **FIFO (runs)** | Per-agent **queued runs** ordered by `createdAt` (`heartbeat.ts` 2248–2253). |
| **Sliding / windowing** | Wake payload **comment window** with counts and `fallbackFetchNeeded` (`server-utils.ts` `normalizePaperclipWakePayload` / `renderPaperclipWakePrompt` 260–333). |
| **Summarization** | **Not a generic summarizer**. Compaction uses **last run summary text** extracted from `resultJson` / error into `handoffMarkdown` (`heartbeat.ts` 1304–1318). |
| **Vector store** | **Not in core heartbeat path** (product may use external tools via agents; not orchestrated here). |
| **Importance scoring** | **Not present**; thresholds are **numeric** (runs, raw input tokens, age). |
| **Stdout capture** | `MAX_CAPTURE_BYTES` / `MAX_EXCERPT_BYTES` in `adapter-utils` process runner (`server-utils.ts` 38–39) — **log memory bound**, not model context. |

### Memory tiers

| Tier | Storage | Purpose |
|------|---------|---------|
| **Working (single run)** | In-memory during `executeRun`; `stdoutExcerpt` / stderr excerpts; `activeRunExecutions` | Live logging, crash guards. |
| **Session / task** | DB: `heartbeat_runs` usage + session ids; `task_sessions`; agent `runtimeConfig` / runtime state | Resume `--resume`, task-key isolation, compaction stats. |
| **Persistent** | PostgreSQL entities (issues, comments, documents), run `contextSnapshot`, cost events | Board truth, audit, wake payloads. |

**Session compaction policy** defaults and adapter overrides are centralized in `adapter-utils/src/session-compaction.ts` (e.g. Claude/Codex use `ADAPTER_MANAGED_SESSION_POLICY` with zero thresholds so Paperclip does not rotate on counts/tokens).

### Token management and budget allocation

- **Session-level raw input token threshold** can force rotation + handoff (`heartbeat.ts` 1283–1290), using **aggregated usage** on runs sharing `sessionIdAfter`.
- **Per-run incremental billing** uses **delta normalization** vs previous run in the same session (`heartbeat.ts` `resolveNormalizedUsageForSession` 1194–1215, `deriveNormalizedUsageDelta` 532–550).
- **Spend budgets** (cents) gate **starting** queued runs via `getInvocationBlock` (`heartbeat.ts` 1973–1980; `budgets.ts` `getInvocationBlock` from 716 onward)—**financial**, not context-window, allocation.

There is **no first-class “prompt token budget allocator”** in the server that trims message arrays; trimming is **adapter-owned** or **data selection** (wake payload, handoff text).

## Code References

```186:194:paperclip/packages/adapter-utils/src/server-utils.ts
export function joinPromptSections(
  sections: Array<string | null | undefined>,
  separator = "\n\n",
) {
  return sections
    .map((value) => (typeof value === "string" ? value.trim() : ""))
    .filter(Boolean)
    .join(separator);
}
```

```423:428:paperclip/packages/adapters/claude-local/src/server/execute.ts
  const prompt = joinPromptSections([
    renderedBootstrapPrompt,
    wakePrompt,
    sessionHandoffNote,
    renderedPrompt,
  ]);
```

```2702:2723:paperclip/server/src/services/heartbeat.ts
    const sessionCompaction = await evaluateSessionCompaction({
      agent,
      sessionId: previousSessionDisplayId ?? runtimeSessionIdForAdapter,
      issueId,
    });
    if (sessionCompaction.rotate) {
      context.paperclipSessionHandoffMarkdown = sessionCompaction.handoffMarkdown;
      context.paperclipSessionRotationReason = sessionCompaction.reason;
      context.paperclipPreviousSessionId = previousSessionDisplayId ?? runtimeSessionIdForAdapter;
      runtimeSessionIdForAdapter = null;
      runtimeSessionParamsForAdapter = null;
      previousSessionDisplayId = null;
      if (sessionCompaction.reason) {
        runtimeWorkspaceWarnings.push(
          `Starting a fresh session because ${sessionCompaction.reason}.`,
        );
      }
    } else {
      delete context.paperclipSessionHandoffMarkdown;
      delete context.paperclipSessionRotationReason;
      delete context.paperclipPreviousSessionId;
    }
```

```1280:1318:paperclip/server/src/services/heartbeat.ts
    let reason: string | null = null;
    if (policy.maxSessionRuns > 0 && runs.length > policy.maxSessionRuns) {
      reason = `session exceeded ${policy.maxSessionRuns} runs`;
    } else if (
      policy.maxRawInputTokens > 0 &&
      latestRawUsage &&
      latestRawUsage.inputTokens >= policy.maxRawInputTokens
    ) {
      reason =
        `session raw input reached ${formatCount(latestRawUsage.inputTokens)} tokens ` +
        `(threshold ${formatCount(policy.maxRawInputTokens)})`;
    } else if (policy.maxSessionAgeHours > 0 && sessionAgeHours >= policy.maxSessionAgeHours) {
      reason = `session age reached ${Math.floor(sessionAgeHours)} hours`;
    }
    ...
    const handoffMarkdown = [
      "Paperclip session handoff:",
      `- Previous session: ${sessionId}`,
      issueId ? `- Issue: ${issueId}` : "",
      `- Rotation reason: ${reason}`,
      latestTextSummary ? `- Last run summary: ${latestTextSummary}` : "",
      "Continue from the current task state. Rebuild only the minimum context you need.",
    ]
```

```49:58:paperclip/packages/adapter-utils/src/session-compaction.ts
export const ADAPTER_SESSION_MANAGEMENT: Record<string, AdapterSessionManagement> = {
  claude_local: {
    supportsSessionResume: true,
    nativeContextManagement: "confirmed",
    defaultSessionCompaction: ADAPTER_MANAGED_SESSION_POLICY,
  },
  codex_local: {
    supportsSessionResume: true,
    nativeContextManagement: "confirmed",
    defaultSessionCompaction: ADAPTER_MANAGED_SESSION_POLICY,
  },
```

## Implications

1. **Memory forensics** should distinguish **Paperclip-managed rotation** (threshold compaction + handoff) from **CLI-internal context** (adapter-managed policies).
2. **Wake payloads** are the primary **server-mediated short-term memory** for “what changed since last run”; agents are instructed to prefer them over refetching (`renderPaperclipWakePrompt` guidance in `server-utils.ts` 319–326).
3. **Long conversations** without rotation rely on **provider session resume**; the server stores **session ids/params**, not full transcripts, unless logged to run stores.
