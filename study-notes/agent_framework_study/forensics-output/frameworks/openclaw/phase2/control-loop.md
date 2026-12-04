# OpenClaw — Phase 2: Control Loop Extraction

## Summary

OpenClaw’s **user-visible agent loop** is a **thin orchestration shell** around **pi-coding-agent / pi-agent-core**: one `activeSession.prompt(...)` call per OpenClaw “attempt” delegates the classical **ReAct-style** cycle (model stream → tool calls → tool results → next model call) to the embedded runtime. OpenClaw adds an **outer `while (true)` retry/compaction/failover layer** in `runEmbeddedPiAgent`, plus **timeouts**, **planning-only retries**, **context-overflow preflight**, and **tool-loop detection** at the `before_tool_call` boundary—not a separate Plan-and-Solve or Tree-of-Thoughts planner in core code.

## Detailed Analysis

### Reasoning pattern

- **Primary**: **ReAct / tool-augmented chat**—documentation describes intake → context → model → tools → streaming → persistence as a single serialized run (`docs/concepts/agent-loop.md`).
- **Embedded delegation**: `runEmbeddedAttempt` builds a session via `createAgentSession` (pi-coding-agent) and ends the model-facing step with `activeSession.prompt(effectivePrompt)`; multi-step tool reasoning happens **inside** that library, not as explicit OpenClaw “phases.”
- **Hybrid resilience**: The outer loop in `runEmbeddedPiAgent` retries on compaction, overflow, auth/failover, and “planning only” incomplete turns—**operational reflection** on failures rather than an explicit reflection agent.

### Core step function anatomy (OpenClaw-owned layers)

1. **Input assembly**: Session load, history sanitize/limit, optional **context engine** `assemble` (may rewrite `messages` and prepend system additions), hooks (`before_prompt_build`, `llm_input`), image attachment resolution, preemptive overflow handling.
2. **LLM call**: `activeSession.prompt` with wrapped `streamFn` (provider routing, transcript repair, idle timeout, cache tracing, etc.).
3. **Output parsing / streaming**: `subscribeEmbeddedPiSession` maps pi events to OpenClaw `assistant` / `tool` / `lifecycle` / `compaction` streams (`emitAgentEvent`).
4. **Action dispatch**: Tools are **pi-agent-core `AgentTool`** instances; execution is invoked by the embedded agent; OpenClaw wraps tools with `before_tool_call`, loop detection, abort, and policy filters (`createOpenClawCodingTools`).

### Termination conditions

| Mechanism | Evidence |
|-----------|----------|
| **Outer retry / step limit** | `while (true)` with `runLoopIterations >= MAX_RUN_LOOP_ITERATIONS` → controlled exhaustion (`run.ts`). |
| **Run timeout** | Documented default `timeoutSeconds` and abort wiring in agent loop doc; `resolveAgentTimeoutMs` + idle timeout wrap on `streamFn` (`attempt.ts`). |
| **LLM idle timeout** | `streamWithIdleTimeout` when `resolveLlmIdleTimeoutMs` > 0 (`attempt.ts`). |
| **Explicit finish** | Model stop reasons and assistant completion handled inside pi stack; silent reply token (`NO_REPLY`) handled at reply layer (see agent-loop doc). |
| **Compaction / overflow** | `PREEMPTIVE_OVERFLOW_ERROR_TEXT`, `skipPromptSubmission`, compaction wait with aggregate timeout (`attempt.ts`); timeout-triggered compaction in outer loop (`run.ts`). |
| **Abort / cancel** | `AbortSignal`, `sessions_yield` path, `abortSessionForYield` (`attempt.ts`). |
| **Error / failover threshold** | Rate-limit profile rotation cap, overload backoff, `handleRetryLimitExhaustion` (`run.ts`). |

### Loop detection mechanisms

- **Configurable detectors** (`genericRepeat`, `knownPollNoProgress`, `pingPong`) with `historySize`, `warningThreshold`, `criticalThreshold`, `globalCircuitBreakerThreshold` in Zod config (`zod-schema.agent-runtime.ts`).
- **Enforcement**: `wrapToolWithBeforeToolCallHook` passes `loopDetection` into `runBeforeToolCallHook`, which calls `detectToolCallLoop`; **critical** loops return `{ blocked: true }` and stop the tool call (`pi-tools.before-tool-call.ts`).
- **Separate concern**: **Messaging duplicate** suppression exists in `subscribeEmbeddedPiSession` state (normalized text tracking)—overlaps with “loop” UX but is distinct from config-driven tool-loop detection.

## Code References

```10:36:/Users/margishah/Agents Architecture/openclaw/docs/concepts/agent-loop.md
An agentic loop is the full “real” run of an agent: intake → context assembly → model inference →
tool execution → streaming replies → persistence. It’s the authoritative path that turns a message
into actions and a final reply, while keeping session state consistent.
// ...
2. `agentCommand` runs the agent:
   - resolves model + thinking/verbose/trace defaults
   - loads skills snapshot
   - calls `runEmbeddedPiAgent` (pi-agent-core runtime)
```

```573:607:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-embedded-runner/run.ts
        while (true) {
          if (runLoopIterations >= MAX_RUN_LOOP_ITERATIONS) {
            const message =
              `Exceeded retry limit after ${runLoopIterations} attempts ` +
              `(max=${MAX_RUN_LOOP_ITERATIONS}).`;
            // ...
            return handleRetryLimitExhaustion({
```

```962:972:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-embedded-runner/run/attempt.ts
      ({ session } = await createAgentSession({
        cwd: resolvedWorkspace,
        agentDir,
        authStorage: params.authStorage,
        modelRegistry: params.modelRegistry,
        model: params.model,
        thinkingLevel: mapThinkingLevel(params.thinkLevel),
        tools: builtInTools,
        customTools: allCustomTools,
        sessionManager,
        settingsManager,
        resourceLoader,
      }));
```

```1964:1972:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-embedded-runner/run/attempt.ts
            if (imageResult.images.length > 0) {
              await abortable(
                activeSession.prompt(effectivePrompt, { images: imageResult.images }),
              );
            } else {
              await abortable(activeSession.prompt(effectivePrompt));
            }
```

```146:165:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-tools.before-tool-call.ts
    const loopResult = detectToolCallLoop(sessionState, toolName, params, args.ctx.loopDetection);

    if (loopResult.stuck) {
      if (loopResult.level === "critical") {
        log.error(`Blocking ${toolName} due to critical loop: ${loopResult.message}`);
        // ...
        return {
          blocked: true,
          reason: loopResult.message,
        };
```

```474:491:/Users/margishah/Agents Architecture/openclaw/src/config/zod-schema.agent-runtime.ts
const ToolLoopDetectionDetectorSchema = z
  .object({
    genericRepeat: z.boolean().optional(),
    knownPollNoProgress: z.boolean().optional(),
    pingPong: z.boolean().optional(),
  })
  .strict()
  .optional();

const ToolLoopDetectionSchema = z
  .object({
    enabled: z.boolean().optional(),
    historySize: z.number().int().positive().optional(),
    warningThreshold: z.number().int().positive().optional(),
    criticalThreshold: z.number().int().positive().optional(),
    globalCircuitBreakerThreshold: z.number().int().positive().optional(),
    detectors: ToolLoopDetectionDetectorSchema,
  })
```

## Implications

- **Forensics**: Treat **two loops**: (1) OpenClaw **run retry** (`runLoopIterations`, failover reasons) and (2) **inner tool loop** inside pi (not directly visible in OpenClaw—correlate tool `stream` events and session transcript).
- **Risk**: Heavy logic in **streamFn wrappers** and retries can obscure whether termination was **model completion**, **abort**, **loop block**, or **retry cap**.
- **Strength**: Strong **operational** termination story (timeouts, compaction-on-timeout, loop block) reduces runaway cost compared to a naive single-loop agent.
