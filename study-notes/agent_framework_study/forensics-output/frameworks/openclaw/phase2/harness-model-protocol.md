# OpenClaw — Phase 2: Harness–Model Protocol

## Summary

The **harness** is the embedded **pi-coding-agent** session plus OpenClaw’s **`streamFn` pipeline** that adapts each provider’s streaming chat completion API. There is **no single proprietary wire format**: OpenClaw branches on **`model.api`** values such as `anthropic-messages`, `openai-responses`, OpenAI WebSocket, Azure variants, etc., applying **transcript-normalization** (tool call IDs, thinking blocks, malformed tool repair) before/inside each request. **Tool calls** follow provider-native encoding on the wire, with OpenClaw compatibility shims (e.g. Anthropic tool payload compat module, OpenAI function/reasoning pair downgrade). **Streaming** is consumed inside pi-agent-core; OpenClaw **re-emits** normalized **agent events** for UI and gateway clients. **Agentic primitives** include a rich **system prompt**, optional **reasoning** streaming, **compaction** events, **sessions_yield** interrupt, and **silent reply** tokens at the reply layer.

## Detailed Analysis

### Message wire format

- **Internal model**: `AgentMessage[]` from pi-agent-core, mutated through `SessionManager` (`attempt.ts`).
- **Provider-facing**: Determined by **pi-ai `Model`** (`params.model.api`, `provider`) and the resolved **`streamFn`** (`registerProviderStreamForModel` → plugin override or `createTransportAwareStreamFnForModel`).
- **Gateway HTTP compatibility**: Separate paths build agent prompts from **OpenAI-compatible** or **Responses** item arrays (`gateway/openai-http.ts`, `gateway/openresponses-prompt.ts`—see codebase map).

### Tool call encoding / decoding

- **Outbound normalization**: `wrapStreamFnSanitizeMalformedToolCalls`, `wrapStreamFnTrimToolCallNames` so pi dispatch matches tool registry names (`attempt.ts`).
- **Argument repair**: Anthropic argument repair and xAI HTML-entity decoding gates on `model.api` / encoding resolution (`attempt.ts` blocks around lines 1241–1254 in read segment).
- **OpenAI Responses**: Special-case branch to **downgrade** incompatible function-call + reasoning message pairs (`attempt.ts` `isOpenAIResponsesApi` block).
- **Anthropic OAuth / tool names**: Commented remap behavior in `pi-tools.ts` (Claude Code-style names) shows **non-transparent** name mapping on some transports.

### Streaming protocol

- **Model stream**: `activeSession.agent.streamFn` returns provider streaming responses consumed by pi stack; wrapped with **idle timeout**, **sensitive stop reason** recovery, optional **Google prompt cache** stream adapter (`attempt.ts`).
- **Application stream**: `subscribeEmbeddedPiSession` translates internal events into **`emitAgentEvent`** payloads with streams `assistant`, `tool`, `lifecycle`, `compaction`, etc. (`infra/agent-events.ts`).

### Multi-provider abstraction strategy

1. **Model registry + resolver** (`resolveModelAsync`, `modelRegistry` passed into `createAgentSession`).
2. **Plugin-provided stream functions** `resolveProviderStreamFn` with fallback **`createTransportAwareStreamFnForModel`** (`provider-stream.ts`).
3. **Provider text transforms** (input/output) optional wrap (`wrapStreamFnTextTransforms`).
4. **Provider system prompt contributions** `resolveProviderSystemPromptContribution` / `transformProviderSystemPrompt` (`attempt.ts`).

### Agentic primitives

| Primitive | Mechanism |
|-----------|-----------|
| **System prompt** | `buildEmbeddedSystemPrompt`, cache boundary, runtime section (`system-prompt.ts`). |
| **Scratchpad / thinking** | Reasoning levels, thinking block strip/replay policies (`transcript-policy`, `dropThinkingBlocks` wrapper in `attempt.ts`). |
| **Interrupts** | `sessions_yield` abort path, `queueSessionsYieldInterruptMessage` (`attempt.sessions-yield.ts` imports in attempt). |
| **Compaction** | SDK compaction + `compaction` events; context engine may own compaction (`run.ts` hook helpers). |
| **Plan visibility** | `emitAgentPlanEvent` import in `run.ts` for structured plan streaming. |

## Code References

```8:34:/Users/margishah/Agents Architecture/openclaw/src/agents/provider-stream.ts
export function registerProviderStreamForModel<TApi extends Api>(params: {
  model: Model<TApi>;
  cfg?: OpenClawConfig;
  agentDir?: string;
  workspaceDir?: string;
  env?: NodeJS.ProcessEnv;
}): StreamFn | undefined {
  const streamFn =
    resolveProviderStreamFn({
      provider: params.model.provider,
      config: params.cfg,
      workspaceDir: params.workspaceDir,
      env: params.env,
      context: {
        config: params.cfg,
        agentDir: params.agentDir,
        workspaceDir: params.workspaceDir,
        provider: params.model.provider,
        modelId: params.model.id,
        model: params.model,
      },
    }) ?? createTransportAwareStreamFnForModel(params.model);
```

```1155:1214:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-embedded-runner/run/attempt.ts
      const isOpenAIResponsesApi =
        params.model.api === "openai-responses" ||
        params.model.api === "azure-openai-responses" ||
        params.model.api === "openai-codex-responses";

      if (
        transcriptPolicy.sanitizeToolCallIds &&
        transcriptPolicy.toolCallIdMode &&
        !isOpenAIResponsesApi
      ) {
        const inner = activeSession.agent.streamFn;
        // ... sanitizeToolCallIdsForCloudCodeAssist ...
      }

      if (isOpenAIResponsesApi) {
        const inner = activeSession.agent.streamFn;
        activeSession.agent.streamFn = (model, context, options) => {
          // ...
          const sanitized = downgradeOpenAIFunctionCallReasoningPairs(messages as AgentMessage[]);
```

```5:17:/Users/margishah/Agents Architecture/openclaw/src/infra/agent-events.ts
export type AgentEventStream =
  | "lifecycle"
  | "tool"
  | "assistant"
  | "error"
  | "item"
  | "plan"
  | "approval"
  | "command_output"
  | "patch"
  | "compaction"
  | "thinking"
  | (string & {});
```

```35:37:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-embedded-subscribe.ts
const THINKING_TAG_SCAN_RE = /<\s*(\/?)\s*(?:think(?:ing)?|thought|antthinking)\s*>/gi;
const FINAL_TAG_SCAN_RE = /<\s*(\/?)\s*final\s*>/gi;
const log = createSubsystemLogger("agent/embedded");
```

```109:113:/Users/margishah/Agents Architecture/openclaw/docs/concepts/agent-loop.md
## Streaming + partial replies

- Assistant deltas are streamed from pi-agent-core and emitted as `assistant` events.
- Block streaming can emit partial replies either on `text_end` or `message_end`.
- Reasoning streaming can be emitted as a separate stream or as block replies.
```

## Implications

- **Forensics**: Correlate **`model.api` + provider** with transcript repair flags; mismatches here are a frequent root cause of **400 errors** from providers.
- **Risk**: Deep **`streamFn` nesting** makes it hard to reason about which layer mutated messages last—use **`cacheTrace` stages** when available.
- **Strength**: **Central event vocabulary** (`AgentEventStream`) decouples provider chaos from UI and automation consumers.
