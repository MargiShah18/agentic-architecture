# OpenClaw — Phase 1: Resilience Analysis

## Summary

Resilience in OpenClaw is **layered by boundary**: gateway RPC validates and **dedupes** agent requests, dispatch wraps agent work in **best-effort task tracking** that must never block the run, and the reply pipeline contains **explicit user-visible fallbacks** for context overflow, rate limits, and overloaded providers. **Subprocess resilience** includes spawn-time fallbacks and narrow errno-based retries (not generic exponential backoff everywhere). **Sandboxing** centers on optional **Docker-backed** agent sandboxes with a persisted registry and file locks, plus extensive path-safety bridges—not a single universal isolation primitive. **Transcript-level guards** prevent provider 400s from orphaned tool calls by flushing or synthesizing tool results where policy allows.

## Detailed Analysis

### Error propagation map

- **Gateway parameter validation**: Invalid `agent` params return structured `INVALID_REQUEST` errors before work starts (`agentHandlers.agent` in `server-methods/agent.ts`).
- **Ingress trust errors**: `agentCommandFromIngress` throws if `senderIsOwner` / `allowModelOverride` are not explicitly set—fail-fast at the trust boundary.
- **Dispatch failures**: `dispatchAgentRunFromGateway` maps rejections to `UNAVAILABLE` shaped errors and records dedupe entries for idempotent clients.
- **Model / mid-turn failures**: `agent-runner-execution.ts` promotes certain embedded/meta errors into user-visible payloads, with careful handling so tool-level 429 text is not overwritten by generic assistant error heuristics.
- **Tool / transcript consistency**: `installSessionToolResultGuard` intercepts `appendMessage` to flush pending tool-call state before incompatible roles arrive, reducing downstream API parse errors.

### Sandboxing mechanisms

- **Docker integration**: `execDockerRaw` and related helpers spawn the `docker` CLI with structured stdout/stderr capture—containers are orchestrated **out-of-process** via Docker, not in-node VMs.
- **Registry + locking**: Sandbox registry read/write uses `acquireSessionWriteLock` around mutations and Zod-validated JSON for on-disk registry files—**metadata safety** and concurrency control around container lifecycle records.
- **Filesystem bridges**: Large `src/agents/sandbox/*` surface implements host/container path mapping, rename safety, and validation helpers—defense in depth for file tools across sandbox boundaries.
- **SSH / remote backends**: Additional backends exist beside Docker (`ssh-backend`, `remote-fs-bridge`), indicating **pluggable isolation/execution environments** rather than “Docker only”.

### Retry and fallback patterns

- **Spawn utilities**: `spawnWithFallback` retries only when `shouldRetry` matches configured errno codes (default **`EBADF`**), then tries alternate spawn options—**targeted low-level retry**, not broad policy.
- **Model/provider fallbacks**: Agent runner code tracks `fallbackProvider`, `fallbackModel`, and `fallbackAttempts` through success returns—suggests **provider rotation** as part of normal reply execution.
- **Background task retries**: `task-executor.ts` exposes helpers like `retryBlockedFlowAsQueuedTaskRun` with explicit `retryable` gating—workflow-level retry separate from LLM calls.

### Recovery mechanisms

- **Gateway restart loop**: `runGatewayLoop` coordinates **draining active tasks**, releasing locks, choosing between **full process respawn** vs **in-process restart**, and Launchd-oriented timing to avoid crash-loop throttling.
- **Command queue draining**: `GatewayDrainingError` rejects new enqueue operations while a restart is pending; `waitForActiveTasks` supports cooperative shutdown.
- **Agent event context sweep**: `sweepStaleRunContexts` removes orphaned per-run context if lifecycle/error completion events were missed.
- **Session / config observation hooks**: Config IO imports `maybeRecoverSuspiciousConfigRead*` utilities—signals optional defensive recovery around suspicious config reads (complementary to validation failures).

## Code References

```234:276:/Users/margishah/Agents Architecture/openclaw/src/gateway/server-methods/agent.ts
  void agentCommandFromIngress(params.ingressOpts, defaultRuntime, params.context.deps)
    .then((result) => {
      const payload = {
        runId: params.runId,
        status: "ok" as const,
        summary: "completed",
        result,
      };
      setGatewayDedupeEntry({
        dedupe: params.context.dedupe,
        key: `agent:${params.idempotencyKey}`,
        entry: {
          ts: Date.now(),
          ok: true,
          payload,
        },
      });
      params.respond(true, payload, undefined, { runId: params.runId });
    })
    .catch((err) => {
      const error = errorShape(ErrorCodes.UNAVAILABLE, String(err));
      const payload = {
        runId: params.runId,
        status: "error" as const,
        summary: String(err),
      };
      setGatewayDedupeEntry({
        dedupe: params.context.dedupe,
        key: `agent:${params.idempotencyKey}`,
        entry: {
          ts: Date.now(),
          ok: false,
          payload,
          error,
        },
      });
      params.respond(false, payload, error, {
        runId: params.runId,
        error: formatForLog(err),
      });
    });
```

```999:1011:/Users/margishah/Agents Architecture/openclaw/src/agents/agent-command.ts
export async function agentCommandFromIngress(
  opts: AgentCommandIngressOpts,
  runtime: RuntimeEnv = defaultRuntime,
  deps: CliDeps = createDefaultDeps(),
) {
  if (typeof opts.senderIsOwner !== "boolean") {
    throw new Error("senderIsOwner must be explicitly set for ingress agent runs.");
  }
  if (typeof opts.allowModelOverride !== "boolean") {
    throw new Error("allowModelOverride must be explicitly set for ingress agent runs.");
  }
  return await agentCommandInternal(
```

```1496:1549:/Users/margishah/Agents Architecture/openclaw/src/auto-reply/reply/agent-runner-execution.ts
  const finalEmbeddedError = runResult?.meta?.error;
  const hasPayloadText = runResult?.payloads?.some((p) => normalizeOptionalString(p.text));
  if (finalEmbeddedError && !hasPayloadText) {
    const errorMsg = finalEmbeddedError.message ?? "";
    if (isContextOverflowError(errorMsg)) {
      params.replyOperation?.fail("run_failed", finalEmbeddedError);
      return {
        kind: "final",
        payload: {
          text: "⚠️ Context overflow — this conversation is too large for the model. Use /new to start a fresh session.",
        },
      };
    }
  }

  // Surface rate limit and overload errors that occur mid-turn (after tool
  // calls) instead of silently returning an empty response. See #36142.
  // Only applies when the assistant produced no valid (non-error) reply text,
  // so tool-level rate-limit messages don't override a successful turn.
  // Prioritize metaErrorMsg (raw upstream error) over errorPayloadText to
  // avoid self-matching on pre-formatted "⚠️" messages from run.ts, and
  // skip already-formatted payloads so tool-specific 429 errors (e.g.
  // browser/search tool failures) are preserved rather than overwritten.
  if (runResult) {
    const hasNonErrorContent = runResult.payloads?.some(
      (p) => !p.isError && !p.isReasoning && hasOutboundReplyContent(p, { trimText: true }),
    );
    if (!hasNonErrorContent) {
      const metaErrorMsg = finalEmbeddedError?.message ?? "";
      const rawErrorPayloadText =
        runResult.payloads?.find(
          (p) => p.isError && hasNonEmptyString(p.text) && !p.text.startsWith("⚠️"),
        )?.text ?? "";
      const errorCandidate = metaErrorMsg || rawErrorPayloadText;
      if (
        errorCandidate &&
        (isRateLimitErrorMessage(errorCandidate) || isOverloadedErrorMessage(errorCandidate))
      ) {
        const isOverloaded = isOverloadedErrorMessage(errorCandidate);
        runResult.payloads = [
          {
            text: isOverloaded
              ? "⚠️ The AI service is temporarily overloaded. Please try again in a moment."
              : "⚠️ API rate limit reached — the model couldn't generate a response. Please try again in a moment.",
            isError: true,
          },
        ];
      }
    }
```

```105:140:/Users/margishah/Agents Architecture/openclaw/src/process/spawn-utils.ts
export async function spawnWithFallback(
  params: SpawnWithFallbackParams,
): Promise<SpawnWithFallbackResult> {
  const spawnImpl = params.spawnImpl ?? spawn;
  const retryCodes = params.retryCodes ?? DEFAULT_RETRY_CODES;
  const baseOptions = { ...params.options };
  const fallbacks = params.fallbacks ?? [];
  const attempts: Array<{ label?: string; options: SpawnOptions }> = [
    { options: baseOptions },
    ...fallbacks.map((fallback) => ({
      label: fallback.label,
      options: { ...baseOptions, ...fallback.options },
    })),
  ];

  let lastError: unknown;
  for (let index = 0; index < attempts.length; index += 1) {
    const attempt = attempts[index];
    try {
      const child = await spawnAndWaitForSpawn(spawnImpl, params.argv, attempt.options);
      return {
        child,
        usedFallback: index > 0,
        fallbackLabel: attempt.label,
      };
    } catch (err) {
      lastError = err;
      const nextFallback = fallbacks[index];
      if (!nextFallback || !shouldRetry(err, retryCodes)) {
        throw err;
      }
      params.onFallback?.(err, nextFallback);
    }
  }

  throw lastError;
}
```

```24:29:/Users/margishah/Agents Architecture/openclaw/src/process/command-queue.ts
export class GatewayDrainingError extends Error {
  constructor() {
    super("Gateway is draining for restart; new tasks are not accepted");
    this.name = "GatewayDrainingError";
  }
}
```

```67:77:/Users/margishah/Agents Architecture/openclaw/src/agents/sandbox/registry.ts
async function withRegistryLock<T>(registryPath: string, fn: () => Promise<T>): Promise<T> {
  const lock = await acquireSessionWriteLock({
    sessionFile: registryPath,
    allowReentrant: false,
    timeoutMs: 60_000,
  });
  try {
    return await fn();
  } finally {
    await lock.release();
  }
}
```

```67:96:/Users/margishah/Agents Architecture/openclaw/src/agents/sandbox/docker.ts
export function execDockerRaw(
  args: string[],
  opts?: ExecDockerRawOptions,
): Promise<ExecDockerRawResult> {
  return new Promise<ExecDockerRawResult>((resolve, reject) => {
    const spawnInvocation = resolveDockerSpawnInvocation(args);
    const child = spawn(spawnInvocation.command, spawnInvocation.args, {
      stdio: ["pipe", "pipe", "pipe"],
      shell: spawnInvocation.shell,
      windowsHide: spawnInvocation.windowsHide,
    });
    const stdoutChunks: Buffer[] = [];
    const stderrChunks: Buffer[] = [];
    let aborted = false;
    // ...
```

```223:263:/Users/margishah/Agents Architecture/openclaw/src/agents/session-tool-result-guard.ts
    if (pendingState.shouldFlushBeforeNonToolResult(nextRole, toolCalls.length)) {
      flushPendingToolResults();
    }
    if (pendingState.shouldFlushBeforeNewToolCalls(toolCalls.length)) {
      flushPendingToolResults();
    }

    const finalMessage = applyBeforeWriteHook(persistMessage(nextMessage));
    if (!finalMessage) {
      return undefined;
    }
    const result = originalAppend(finalMessage as never);

    const sessionFile = (
      sessionManager as { getSessionFile?: () => string | null }
    ).getSessionFile?.();
    if (sessionFile) {
      emitSessionTranscriptUpdate({
        sessionFile,
        sessionKey: opts?.sessionKey,
        message: finalMessage,
        messageId: typeof result === "string" ? result : undefined,
      });
    }

    if (toolCalls.length > 0) {
      pendingState.trackToolCalls(toolCalls);
    }

    return result;
  };

  // Monkey-patch appendMessage with our guarded version.
  sessionManager.appendMessage = guardedAppend as SessionManager["appendMessage"];
```

```173:192:/Users/margishah/Agents Architecture/openclaw/src/infra/agent-events.ts
/**
 * Sweep stale run contexts that exceeded the given TTL.
 * Guards against orphaned entries when lifecycle "end"/"error" events are missed.
 */
export function sweepStaleRunContexts(maxAgeMs = 30 * 60 * 1000): number {
  const state = getAgentEventState();
  const now = Date.now();
  let swept = 0;
  for (const [runId, ctx] of state.runContextById.entries()) {
    const lastSeen = ctx.lastActiveAt ?? ctx.registeredAt;
    const age = lastSeen ? now - lastSeen : Infinity;
    if (age > maxAgeMs) {
      state.runContextById.delete(runId);
      state.seqByRun.delete(runId);
      swept++;
    }
  }
  return swept;
}
```

## Implications

- **Strengths**: User-visible degradation paths for **context overflow** and **rate limits** reduce “silent empty reply” failure modes; transcript guards address **real provider failure classes** (orphaned tool calls). Gateway restart logic acknowledges **supervisor realities** (Launchd throttling).
- **Risks**: `void` dispatch means clients must implement **idempotency + run tracking** themselves to observe failures that occur after the initial accept frame. Docker sandboxing depends on **correct host integration**; misconfiguration surfaces as tooling errors, not automatic containment upgrades.
- **Forensics**: For a failed turn, triangulate **`agent` RPC dedupe entry`**, **`emitAgentEvent` error/lifecycle streams**, **transcript lines around the failure timestamp**, and **sandbox registry entries** if tools touched containerized resources.
