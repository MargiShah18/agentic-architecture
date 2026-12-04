# Paperclip — Phase 1: Resilience Analysis

## Summary

Resilience is **layered**: **adapter results** (exit code, timeout flag, `errorMessage` / `errorCode`) are normalized into **terminal run statuses**; **unexpected throws** are caught and mapped to `failed` with `errorCode: "adapter_failed"`; **process loss** after server restart triggers **one automatic retry** for tracked local adapters; **orphaned `running` rows** are reaped on a schedule. **Sandboxing** is **not a browser-style sandbox**: local agents run as **host OS child processes** with injected env; plugins run as **separate worker processes** with RPC. **Parsing errors** on plugin IPC are **logged and dropped** (no crash). **Fallbacks** include unknown adapter types mapping to **`processAdapter`** and degraded JWT injection (warn + continue).

## Error propagation map

### 1. Adapter-reported failures (expected path)

After `adapter.execute` returns, heartbeat computes `outcome` from `timedOut`, `exitCode`, and `errorMessage`, then persists structured fields:

```2986:3054:paperclip/server/src/services/heartbeat.ts
      let outcome: "succeeded" | "failed" | "cancelled" | "timed_out";
      const latestRun = await getRun(run.id);
      if (latestRun?.status === "cancelled") {
        outcome = "cancelled";
      } else if (adapterResult.timedOut) {
        outcome = "timed_out";
      } else if ((adapterResult.exitCode ?? 0) === 0 && !adapterResult.errorMessage) {
        outcome = "succeeded";
      } else {
        outcome = "failed";
      }

      let logSummary: { bytes: number; sha256?: string; compressed: boolean } | null = null;
      if (handle) {
        logSummary = await runLogStore.finalize(handle);
      }

      const status =
        outcome === "succeeded"
          ? "succeeded"
          : outcome === "cancelled"
            ? "cancelled"
            : outcome === "timed_out"
              ? "timed_out"
              : "failed";

      const usageJson =
        normalizedUsage || adapterResult.costUsd != null
          ? ({
              ...(normalizedUsage ?? {}),
              ...(rawUsage ? {
                rawInputTokens: rawUsage.inputTokens,
                rawCachedInputTokens: rawUsage.cachedInputTokens,
                rawOutputTokens: rawUsage.outputTokens,
              } : {}),
              ...(sessionUsageResolution.derivedFromSessionTotals ? { usageSource: "session_delta" } : {}),
              ...((nextSessionState.displayId ?? nextSessionState.legacySessionId)
                ? { persistedSessionId: nextSessionState.displayId ?? nextSessionState.legacySessionId }
                : {}),
              sessionReused: runtimeForAdapter.sessionId != null || runtimeForAdapter.sessionDisplayId != null,
              taskSessionReused: taskSessionForRun != null,
              freshSession: runtimeForAdapter.sessionId == null && runtimeForAdapter.sessionDisplayId == null,
              sessionRotated: sessionCompaction.rotate,
              sessionRotationReason: sessionCompaction.reason,
              provider: readNonEmptyString(adapterResult.provider) ?? "unknown",
              biller: resolveLedgerBiller(adapterResult),
              model: readNonEmptyString(adapterResult.model) ?? "unknown",
              ...(adapterResult.costUsd != null ? { costUsd: adapterResult.costUsd } : {}),
              billingType: normalizeLedgerBillingType(adapterResult.billingType),
            } as Record<string, unknown>)
          : null;

      await setRunStatus(run.id, status, {
        finishedAt: new Date(),
        error:
          outcome === "succeeded"
            ? null
            : redactCurrentUserText(
                adapterResult.errorMessage ?? (outcome === "timed_out" ? "Timed out" : "Adapter failed"),
                currentUserRedactionOptions,
              ),
        errorCode:
          outcome === "timed_out"
            ? "timeout"
            : outcome === "cancelled"
              ? "cancelled"
              : outcome === "failed"
                ? (adapterResult.errorCode ?? "adapter_failed")
                : null,
```

**Propagation**: tool/LLM errors inside the child CLI are expected to surface as **non-zero exit** or adapter-populated **`errorMessage`** → persisted on the run → live event → UI.

### 2. Exceptions during adapter execution (inner catch)

Throws from the adapter pipeline become run failures; log store finalization is **best-effort** (nested try/catch):

```3125:3188:paperclip/server/src/services/heartbeat.ts
    } catch (err) {
      const message = redactCurrentUserText(
        err instanceof Error ? err.message : "Unknown adapter failure",
        await getCurrentUserRedactionOptions(),
      );
      logger.error({ err, runId }, "heartbeat execution failed");

      let logSummary: { bytes: number; sha256?: string; compressed: boolean } | null = null;
      if (handle) {
        try {
          logSummary = await runLogStore.finalize(handle);
        } catch (finalizeErr) {
          logger.warn({ err: finalizeErr, runId }, "failed to finalize run log after error");
        }
      }

      const failedRun = await setRunStatus(run.id, "failed", {
        error: message,
        errorCode: "adapter_failed",
        finishedAt: new Date(),
        stdoutExcerpt,
        stderrExcerpt,
        logBytes: logSummary?.bytes,
        logSha256: logSummary?.sha256,
        logCompressed: logSummary?.compressed ?? false,
      });
      await setWakeupStatus(run.wakeupRequestId, "failed", {
        finishedAt: new Date(),
        error: message,
      });

      if (failedRun) {
        await appendRunEvent(failedRun, seq++, {
          eventType: "error",
          stream: "system",
          level: "error",
          message,
        });
        await releaseIssueExecutionAndPromote(failedRun);

        await updateRuntimeState(agent, failedRun, {
          exitCode: null,
          signal: null,
          timedOut: false,
          errorMessage: message,
        }, {
          legacySessionId: runtimeForAdapter.sessionId,
        });

        if (taskKey && (previousSessionParams || previousSessionDisplayId || taskSession)) {
          await upsertTaskSession({
            companyId: agent.companyId,
            agentId: agent.id,
            adapterType: agent.adapterType,
            taskKey,
            sessionParamsJson: previousSessionParams,
            sessionDisplayId: previousSessionDisplayId,
            lastRunId: failedRun.id,
            lastError: message,
          });
        }
      }

      await finalizeAgentStatus(agent.id, "failed");
    }
```

### 3. Setup failures before inner try (outer catch)

If setup throws before the inner handler runs, an **outer catch** records failure with **defensive `.catch(() => undefined)`** on DB calls to avoid losing the failure signal when persistence itself errors:

```3190:3223:paperclip/server/src/services/heartbeat.ts
    } catch (outerErr) {
          // Setup code before adapter.execute threw (e.g. ensureRuntimeState, resolveWorkspaceForRun).
          // The inner catch did not fire, so we must record the failure here.
          const message = outerErr instanceof Error ? outerErr.message : "Unknown setup failure";
          logger.error({ err: outerErr, runId }, "heartbeat execution setup failed");
          await setRunStatus(runId, "failed", {
            error: message,
            errorCode: "adapter_failed",
            finishedAt: new Date(),
          }).catch(() => undefined);
          await setWakeupStatus(run.wakeupRequestId, "failed", {
            finishedAt: new Date(),
            error: message,
          }).catch(() => undefined);
          const failedRun = await getRun(runId).catch(() => null);
          if (failedRun) {
            // Emit a run-log event so the failure is visible in the run timeline,
            // consistent with what the inner catch block does for adapter failures.
            await appendRunEvent(failedRun, 1, {
              eventType: "error",
              stream: "system",
              level: "error",
              message,
            }).catch(() => undefined);
            await releaseIssueExecutionAndPromote(failedRun).catch(() => undefined);
          }
          // Ensure the agent is not left stuck in "running" if the inner catch handler's
          // DB calls threw (e.g. a transient DB error in finalizeAgentStatus).
          await finalizeAgentStatus(run.agentId, "failed").catch(() => undefined);
        } finally {
          await releaseRuntimeServicesForRun(run.id).catch(() => undefined);
          activeRunExecutions.delete(run.id);
          await startNextQueuedRunForAgent(run.agentId);
        }
```

### 4. Agent missing (early return)

```2288:2302:paperclip/server/src/services/heartbeat.ts
    const agent = await getAgent(run.agentId);
    if (!agent) {
      await setRunStatus(runId, "failed", {
        error: "Agent not found",
        errorCode: "agent_not_found",
        finishedAt: new Date(),
      });
      await setWakeupStatus(run.wakeupRequestId, "failed", {
        finishedAt: new Date(),
        error: "Agent not found",
      });
      const failedRun = await getRun(runId);
      if (failedRun) await releaseIssueExecutionAndPromote(failedRun);
      return;
    }
```

### 5. Non-fatal side effects (issue comments)

Failures posting issue comments are **logged to stderr stream** only; they do not flip run outcome:

```2962:2967:paperclip/server/src/services/heartbeat.ts
          } catch (err) {
            await onLog(
              "stderr",
              `[paperclip] Failed to post adapter-managed runtime comment: ${err instanceof Error ? err.message : String(err)}\n`,
            );
          }
```

### 6. Plugin worker JSON-RPC parse errors

Malformed worker lines are **warned and ignored** — worker stays up if possible:

```432:441:paperclip/server/src/services/plugin-worker-manager.ts
    let message: unknown;
    try {
      message = parseMessage(line);
    } catch (err) {
      if (err instanceof JsonRpcParseError) {
        log.warn({ rawLine: line.slice(0, 200) }, "unparseable message from worker");
      } else {
        log.warn({ err }, "error parsing worker message");
      }
      return;
    }
```

## Sandboxing mechanisms

| Surface | Mechanism | Notes |
|---------|-----------|------|
| Local CLI adapters | `child_process.spawn`, cwd/env injection | Trust boundary = host OS user; flags like `dangerouslySkipPermissions` appear in adapter config (e.g. Claude adapter) |
| Plugins | Separate Node worker, JSON-RPC | **Process isolation**; not a seccomp/Firecracker sandbox |
| HTTP adapter | Outbound HTTP | Network trust depends on deployment |

There is **no evidence** in the examined paths of gVisor/WASM/seccomp for agent code — resilience is **operational** (timeouts, retries, logging), not **kernel-level containment**.

## Retry and fallback patterns

### Process-loss retry (server restart / lost handle)

```2117:2142:paperclip/server/src/services/heartbeat.ts
      const shouldRetry = tracksLocalChild && !!run.processPid && (run.processLossRetryCount ?? 0) < 1;
      const baseMessage = run.processPid
        ? `Process lost -- child pid ${run.processPid} is no longer running`
        : "Process lost -- server may have restarted";

      let finalizedRun = await setRunStatus(run.id, "failed", {
        error: shouldRetry ? `${baseMessage}; retrying once` : baseMessage,
        errorCode: "process_lost",
        finishedAt: now,
      });
      await setWakeupStatus(run.wakeupRequestId, "failed", {
        finishedAt: now,
        error: shouldRetry ? `${baseMessage}; retrying once` : baseMessage,
      });
      if (!finalizedRun) finalizedRun = await getRun(run.id);
      if (!finalizedRun) continue;

      let retriedRun: typeof heartbeatRuns.$inferSelect | null = null;
      if (shouldRetry) {
        const agent = await getAgent(run.agentId);
        if (agent) {
          retriedRun = await enqueueProcessLossRetry(finalizedRun, agent, now);
        }
      } else {
        await releaseIssueExecutionAndPromote(finalizedRun);
      }
```

Schema supports retry lineage via `retryOfRunId` / `processLossRetryCount` on `heartbeat_runs` (`packages/db/src/schema/heartbeat_runs.ts`).

### Unknown adapter type fallback

`getServerAdapter` → `processAdapter` when type unknown (`registry.ts` lines 314–315, cited in component-model report).

### JWT missing

Warn and execute without `PAPERCLIP_API_KEY` when secret invalid (`heartbeat.ts` 2898–2907).

### Plugin worker crashes

`plugin-worker-manager` tracks **consecutive crashes** and **exponential backoff** (fields at lines 384–388 in the manager file); auto-restart is configurable (`autoRestart`).

## Recovery mechanisms

- **Orphan reap + resume queue**: on startup and periodic interval (`server/src/index.ts` 581–619).
- **Detached process detection**: special `errorCode` path when PID alive but handle lost (`reapOrphanedRuns`, lines 2094–2114 in `heartbeat.ts`).
- **Issue orchestration unlock**: `releaseIssueExecutionAndPromote` on terminal/failed paths to avoid stuck issue execution slots.
- **Fire-and-forget error containment**: `void executeRun(...).catch(...)` on queued dispatch prevents unhandled rejection from taking down the scheduler tick.

## Implications

1. **LLM/tool errors** are only as structured as each adapter’s `AdapterExecutionResult` — cross-adapter forensics may need normalized codes (some use `errorCode`, some may rely on stderr excerpts).
2. **Single retry** for process loss is explicit; chronic instability will still surface as failures after the second loss.
3. **Plugin parse drops** improve availability but can **hide worker corruption** until logs are inspected.
4. **Security posture** is “trusted local dev / trusted deployment” — resilience docs should not be confused with **hard multi-tenant isolation**.
