# OpenClaw — Phase 2: Memory Orchestration

## Summary

Memory and context are **split across three mechanisms**: (1) a **large static/dynamic system prompt** built by `buildAgentSystemPrompt` / `buildEmbeddedSystemPrompt` (skills, bootstrap files, workspace notes, optional **memory section** from plugins); (2) **transcript-backed working memory** in `SessionManager` / `activeSession.messages`, shaped by sanitization, **turn limits**, heartbeat filtering, and **image pruning**; (3) an optional **pluggable context engine** (`ContextEngine.assemble` / `compact` / `afterTurn`) that can reorder or replace messages under a **token budget**. **Compaction** (automatic or engine-owned) acts as summarization/eviction for long sessions. **Vector retrieval** is not hard-coded in core; it is expected via **memory plugins** and context-engine implementations.

## Detailed Analysis

### Context assembly order (conceptual)

Evidence-backed ordering for the **embedded pi path**:

1. **System prompt (stable → dynamic)**: `buildEmbeddedSystemPrompt` → `buildAgentSystemPrompt` builds sections (identity, safety, skills, memory guidance, docs, project context). A **cache boundary** comment marks stable vs volatile splits for Anthropic-style caching (`system-prompt.ts`).
2. **Plugin/provider transforms**: `transformProviderSystemPrompt` after base build (`attempt.ts`).
3. **System prompt report / bootstrap**: `buildSystemPromptReport`, context files, workspace notes (wired through embedded run).
4. **Hooks**: `before_prompt_build` can inject `prependContext` / `systemPrompt` / `prependSystemContext` / `appendSystemContext` (documented in `agent-loop.md`).
5. **Context engine layer** (if not `legacy`): `assembleAttemptContextEngine` may replace `activeSession.agent.state.messages` and **prepend** `systemPromptAddition` onto the effective system prompt (`attempt.ts`). When a non-legacy engine is active, **inline memory section** can be omitted: `includeMemorySection: !params.contextEngine || params.contextEngine.info.id === "legacy"`.
6. **History / messages**: Loaded session → `sanitizeSessionHistory` → `validateReplayTurns` → `filterHeartbeatPairs` → **`limitHistoryTurns`** (DM limits) → optional **tool_use/tool_result pairing repair** → assigned to agent state; **pre-prompt** prune of processed history images; optional merge of orphaned trailing user message with incoming prompt (`attempt.ts`).
7. **User input**: `effectivePrompt` string passed to `activeSession.prompt` (plus optional **prompt-local images**).

There is no single function named “assemble all”; the **order above** reflects actual call sequencing in `runEmbeddedAttempt`.

### Eviction / reduction policies

| Policy | Role |
|--------|------|
| **Sliding / turn window** | `limitHistoryTurns` after heartbeat filter—bounds transcript length by configured DM history (`attempt.ts`). |
| **Structural repair / drop** | `sanitizeToolUseResultPairing` can drop errored assistant results when truncation orphans tool pairs (`attempt.ts`). |
| **Truncation (tool results)** | `truncateOversizedToolResultsInSessionManager` during preemptive overflow route (`attempt.ts`). |
| **Summarization** | **Compaction** paths (SDK + hooks `before_compaction` / `after_compaction`; engine may `ownsCompaction`). |
| **Vector store / RAG** | **Delegated** to `ContextEngine` + **memory plugins** (`buildMemoryPromptSection` aggregates plugin prompt builders; `memory-state.ts`). |
| **Importance scoring** | Not observed as a first-class core algorithm; budgeting is primarily **token estimates** + compaction triggers. |

### Memory tiers

| Tier | Representation |
|------|------------------|
| **Working** | In-process `SessionManager` / agent `messages` for the active run; steered via `queueEmbeddedPiMessage` (see Phase 1 execution doc). |
| **Session** | Session JSON / transcript on disk (session file), write-locked during runs (`session-write-lock` usage in attempt imports). |
| **Persistent / long-term** | **Plugin memory capability** (prompt sections, flush plans, corpus supplements restored from plugin cache on reload—see Phase 1 `loader.ts` references); not a single global DB API in core. |

### Token management and budget allocation

- **`contextTokenBudget`**: Passed into context engine `assemble` as `tokenBudget` (`attempt.context-engine-helpers.ts` / `context-engine/types.ts`).
- **Reserve tokens**: `settingsManager.getCompactionReserveTokens()` participates in preemptive compaction decisions (`attempt.ts`).
- **Context window**: Used to size tool-result guard context (`installToolResultContextGuard` uses model `contextWindow` / `maxTokens` with `DEFAULT_CONTEXT_TOKENS` fallback—`attempt.ts`).
- **Diagnostics**: Pre-prompt debug log summarizes message counts, text chars, image blocks, system/prompt lengths (`attempt.ts`).

## Code References

```224:238:/Users/margishah/Agents Architecture/openclaw/src/context-engine/types.ts
  assemble(params: {
    sessionId: string;
    sessionKey?: string;
    messages: AgentMessage[];
    tokenBudget?: number;
    /** Tool names available for this run so engines can align prompt guidance with runtime tool access. */
    availableTools?: Set<string>;
    /** Active memory citation mode when engines want to mirror memory prompt guidance. */
    citationsMode?: MemoryCitationsMode;
    /** Current model identifier (e.g. "claude-opus-4", "gpt-4o", "qwen2.5-7b").
     *  Allows context engine plugins to adapt formatting per model. */
    model?: string;
    /** The incoming user prompt for this turn (useful for retrieval-oriented engines). */
    prompt?: string;
  }): Promise<AssembleResult>;
```

```1341:1365:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-embedded-runner/run/attempt.ts
        if (params.contextEngine) {
          try {
            const assembled = await assembleAttemptContextEngine({
              contextEngine: params.contextEngine,
              sessionId: params.sessionId,
              sessionKey: params.sessionKey,
              messages: activeSession.messages,
              tokenBudget: params.contextTokenBudget,
              availableTools: new Set(effectiveTools.map((tool) => tool.name)),
              citationsMode: params.config?.memory?.citations,
              modelId: params.modelId,
              ...(params.prompt !== undefined ? { prompt: params.prompt } : {}),
            });
            // ...
            if (assembled.systemPromptAddition) {
              systemPromptText = prependSystemPromptAddition({
                systemPrompt: systemPromptText,
                systemPromptAddition: assembled.systemPromptAddition,
              });
```

```1319:1338:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-embedded-runner/run/attempt.ts
        const heartbeatFiltered = filterHeartbeatPairs(
          validated,
          heartbeatSummary?.ackMaxChars,
          heartbeatSummary?.prompt,
        );
        const truncated = limitHistoryTurns(
          heartbeatFiltered,
          getDmHistoryLimitFromSessionKey(params.sessionKey, params.config),
        );
        // ...
        if (limited.length > 0) {
          activeSession.agent.state.messages = limited;
        }
```

```895:898:/Users/margishah/Agents Architecture/openclaw/src/agents/system-prompt.ts
  // Keep large stable prompt context above this seam so Anthropic-family
  // transports can reuse it across labs and turns. Dynamic group/session
  // additions and volatile project context below it are the primary cache invalidators.
  lines.push(SYSTEM_PROMPT_CACHE_BOUNDARY);
```

```199:218:/Users/margishah/Agents Architecture/openclaw/src/plugins/memory-state.ts
export function buildMemoryPromptSection(params: {
  availableTools: Set<string>;
  citationsMode?: MemoryCitationsMode;
}): string[] {
  const primary =
    memoryPluginState.capability?.capability.promptBuilder?.(params) ??
    memoryPluginState.promptBuilder?.(params) ??
    [];
  const supplements = memoryPluginState.promptSupplements
    // Keep supplement order stable even if plugin registration order changes.
    .toSorted((left, right) => left.pluginId.localeCompare(right.pluginId))
    .flatMap((registration) => registration.builder(params));
  return [...primary, ...supplements];
}
```

## Implications

- **Forensics**: For “what did the model see,” reconstruct **system prompt report + hook mutations + context engine output + final message array** immediately before `prompt`.
- **Risk**: Multiple writers to **system prompt** and **messages** (hooks, engine, orphan repair) can make diffs hard without `cacheTrace` debug stages enabled.
- **Strength**: **Context engine** interface is a clean extension point for **RAG / tiered memory** without forking the runner.
