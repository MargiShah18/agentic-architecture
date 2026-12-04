# Paperclip — Phase 2: Control Loop Extraction

## Summary

Paperclip’s **control plane** implements a **single-shot “heartbeat run”** per invocation: load persisted `contextSnapshot`, enrich it with DB-backed issue/project/workspace state, then call **one** `adapter.execute(...)`. There is **no in-repo ReAct / Plan-and-Solve / ToT orchestrator** that iterates tool–model cycles at the framework layer. **Multi-turn reasoning and tool use** live inside **external CLIs or gateways** (e.g. Claude Code with `--max-turns`, stream-json parsing). Termination combines **adapter process timeout**, **provider max-turns** (surfaced as `clearSession`), **explicit budget gates** before claim, **FIFO concurrency caps** per agent, and **orphan / child-process** recovery—not cognitive “loop detection” in the harness.

## Detailed Analysis

### Reasoning pattern

| Pattern | In Paperclip core? | Evidence |
|--------|---------------------|----------|
| ReAct / agentic loop | **Delegated** to execution plane | One `adapter.execute` per run; adapters spawn long-lived CLIs that implement their own loops. |
| Plan-and-Solve / Reflection / ToT | **Not implemented** as first-class orchestration | No planner graph or reflection controller in `heartbeat.ts`; Phase 1 already describes linear run FSM. |
| Hybrid | **Scheduler + burst execution** | `setInterval` ticks enqueue work (`server/src/index.ts` per Phase 1); each run is still linear `setup → adapter → finalize`. |

The **closest “agentic” pattern** is **prompt assembly** (bootstrap, wake delta, session handoff, heartbeat template) passed as **stdin** to Claude (`claude-local`), which is **context shaping**, not a framework reasoning controller.

### Core step function anatomy

Per run, the anatomy is:

1. **Input assembly** — Start from `run.contextSnapshot`, join issue/project rows, workspace realization, secrets-resolved `runtimeConfig`, company skills, wake payload, session compaction decision, then `runtimeForAdapter` (`sessionId` / `sessionParams` / `taskKey`). See `executeRun` in `heartbeat.ts` (context load at 2306, enrichment through ~2729, adapter call ~2909).

2. **“LLM call” boundary** — Not an in-process LLM API call from the server. The server calls **`getServerAdapter(agent.adapterType).execute({...})`**, which for local adapters is **child process spawn** with env + stdin prompt (`claude-local/src/server/execute.ts`).

3. **Output parsing** — **Stdout/stderr streams** are appended to run logs; structured outcomes come from **adapter-specific parsers** (e.g. `parseClaudeStreamJson`, `isClaudeMaxTurnsResult` in `claude-local/src/server/parse.ts`). The harness persists `usageJson`, `resultJson`, session fields from `AdapterExecutionResult`.

4. **Action dispatch** — **No central tool router** in the harness. “Actions” are **side effects of the external agent** (CLI) plus **post-run** server updates (cost events, runtime state, issue execution release). Optional **MCP server** (`packages/mcp-server`) exposes tools to *clients* that call Paperclip’s HTTP API—not the heartbeat loop itself.

### Termination conditions

| Mechanism | Role |
|-----------|------|
| **Step / turn limit** | Passed through to Claude as `--max-turns` when `maxTurnsPerRun > 0` (`claude-local/src/server/execute.ts` 333–334, 446). Parser marks max-turns outcomes (`parse.ts` 157–167). |
| **Process timeout** | `timeoutSec` / `graceSec` on `runChildProcess` (`claude-local` 263–264, 487–494; generic `process` adapter 34–52). |
| **Explicit finish** | Run FSM moves to terminal statuses after adapter returns; `question` on `AdapterExecutionResult` supports **human-in-the-loop** style pauses (types in `adapter-utils/src/types.ts` 87–94). |
| **Token limit (per session)** | **Session compaction** rotates session when **cumulative raw input tokens** (among other thresholds) exceed policy (`heartbeat.ts` `evaluateSessionCompaction` 1283–1292). Distinct from per-request LLM `max_tokens`. |
| **Budget / policy** | `claimQueuedRun` calls `budgets.getInvocationBlock` and **cancels** the run if blocked (`heartbeat.ts` 1973–1980). |
| **Concurrency** | `maxConcurrentRuns` caps parallel runs per agent (`heartbeat.ts` 1941–1950, 2243–2246). |
| **Error threshold / retries** | **Claude-specific**: one **retry without `--resume`** on unknown session errors (`claude-local/src/server/execute.ts` 601–616). Orphaned-run **re-queue** is infrastructure-level (Phase 1 / `heartbeat.ts` references), not reasoning retries. |

### Loop detection mechanisms

- **No harness-level detection** of repetitive tool sequences or identical prompts.
- **Operational guards**: `activeRunExecutions` prevents overlapping in-process state for the same run id (Phase 1); **session compaction** prevents unbounded growth of **session-scoped** usage in DB (`evaluateSessionCompaction`).
- **Provider-reported** max turns (`isClaudeMaxTurnsResult`) clears session to avoid stale continuation (`claude-local` `toAdapterResult` 574–598).

## Code References

```2306:2310:paperclip/server/src/services/heartbeat.ts
    const context = parseObject(run.contextSnapshot);
    const taskKey = deriveTaskKeyWithHeartbeatFallback(context, null);
    const sessionCodec = getAdapterSessionCodec(agent.adapterType);
    const issueId = readNonEmptyString(context.issueId);
```

```2909:2921:paperclip/server/src/services/heartbeat.ts
      const adapterResult = await adapter.execute({
        runId: run.id,
        agent,
        runtime: runtimeForAdapter,
        config: runtimeConfig,
        context,
        onLog,
        onMeta: onAdapterMeta,
        onSpawn: async (meta) => {
          await persistRunProcessMetadata(run.id, meta);
        },
        authToken: authToken ?? undefined,
      });
```

```423:428:paperclip/packages/adapters/claude-local/src/server/execute.ts
  const prompt = joinPromptSections([
    renderedBootstrapPrompt,
    wakePrompt,
    sessionHandoffNote,
    renderedPrompt,
  ]);
```

```437:447:paperclip/packages/adapters/claude-local/src/server/execute.ts
  const buildClaudeArgs = (resumeSessionId: string | null) => {
    const args = ["--print", "-", "--output-format", "stream-json", "--verbose"];
    if (resumeSessionId) args.push("--resume", resumeSessionId);
    if (dangerouslySkipPermissions) args.push("--dangerously-skip-permissions");
    if (chrome) args.push("--chrome");
    // Skip --model for Bedrock: Anthropic-style model IDs (e.g. "claude-opus-4-6") are not
    // valid Bedrock model identifiers.  Let the CLI use its own configured model instead.
    if (model && !isBedrockAuth(effectiveEnv)) args.push("--model", model);
    if (effort) args.push("--effort", effort);
    if (maxTurns > 0) args.push("--max-turns", String(maxTurns));
```

```157:167:paperclip/packages/adapters/claude-local/src/server/parse.ts
export function isClaudeMaxTurnsResult(parsed: Record<string, unknown> | null | undefined): boolean {
  if (!parsed) return false;

  const subtype = asString(parsed.subtype, "").trim().toLowerCase();
  if (subtype === "error_max_turns") return true;

  const stopReason = asString(parsed.stop_reason, "").trim().toLowerCase();
  if (stopReason === "max_turns") return true;

  const resultText = asString(parsed.result, "").trim();
  return /max(?:imum)?\s+turns?/i.test(resultText);
}
```

```1973:1980:paperclip/server/src/services/heartbeat.ts
    const context = parseObject(run.contextSnapshot);
    const budgetBlock = await budgets.getInvocationBlock(run.companyId, run.agentId, {
      issueId: readNonEmptyString(context.issueId),
      projectId: readNonEmptyString(context.projectId),
    });
    if (budgetBlock) {
      await cancelRunInternal(run.id, budgetBlock.reason);
      return null;
    }
```

## Implications

1. **Forensics scope**: attributing “ReAct behavior” to Paperclip usually means attributing it to **a specific adapter / CLI version**, not the server repo.
2. **Deterministic policy hooks** live in **heartbeat** (budget, compaction, concurrency); **non-deterministic reasoning** is **opaque** inside provider tools unless transcripts are logged (stdout parsing to `TranscriptEntry` types).
3. **Extending control loops** requires either a **new adapter** that implements its own loop, or **external orchestration** that chains multiple heartbeat runs via API—neither is provided as a built-in cognitive graph.
