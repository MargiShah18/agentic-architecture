# OpenClaw — Phase 2: Tool Interface Analysis

## Summary

Tools are modeled primarily as **`AgentTool` objects from `@mariozechner/pi-agent-core`**, often with **TypeBox (`@sinclair/typebox`) schemas** for parameters in OpenClaw’s first-party tools (`AnyAgentTool` alias in `tools/common.ts`). OpenClaw **normalizes** schemas per provider (`normalizeToolParameters` / `normalizeToolParameterSchema` in `pi-tools.schema.ts`), splits **built-in vs custom** tools for the SDK (`splitSdkTools`), optionally attaches **client-hosted tools** (OpenResponses-style) via `toClientToolDefinitions`, then wraps execution with **policy pipelines**, **`before_tool_call` hooks**, **loop detection**, and optional **abort propagation**. Registration surfaces include **`createOpenClawCodingTools`**, **plugin registry factories**, and **MCP/bundle materialization**.

## Detailed Analysis

### Tool modeling

- **Core type**: `AgentToolWithMeta` / `AnyAgentTool` extends pi-agent-core’s `AgentTool` (`tools/common.ts`).
- **Schema style**: First-party tools predominantly use **TypeBox** `Type.Object(...)` (example: `sessions-spawn-tool.ts`).
- **Protocols**: Not a single Python-style `@tool` decorator in core; plugins use **factory functions** `(ctx) => tool` registered on the plugin registry (Phase 1 `registry.ts`).
- **Zod**: Used heavily for **config** (`AgentToolsSchema`, `ToolsSchema` in `zod-schema.agent-runtime.ts`), not typically as the per-tool parameter schema in the hot path.

### Schema generation methods

- **Authoring**: TypeBox schemas co-located with tool implementations.
- **Normalization pipeline**: `normalizeToolParameters` ensures provider-safe JSON Schema (“OpenAI rejects root-level union schemas”, Gemini vs Anthropic constraint stripping—comments in `pi-tools.ts`).
- **MCP**: `buildMcpToolSchema` bridges MCP tool metadata to schema entries (`gateway/mcp-http.schema.ts`—referenced from search).
- **Client tools**: `ClientToolDefinition` type for hosted tools with `function.name` / `parameters` records (`command/shared-types.ts`).

### Built-in tool inventory (pattern)

OpenClaw centralizes **coding / workspace / messaging / sessions** tools through `createOpenClawCodingTools` (`pi-tools.ts`), with additional tools from plugins and channel-specific behavior. An exhaustive inventory is intentionally omitted here; forensics should grep `createOpenClawCodingTools` exports and `src/agents/tools/*.ts`.

### Registration and discovery

- **Static composition**: `splitSdkTools` separates SDK built-ins from custom tools before `createAgentSession` (`attempt.ts`).
- **Dynamic plugins**: `registerTool` on plugin activation; optional MCP bundles `materializeBundleMcpToolsForRun` (`attempt.ts` imports).
- **Policy**: `applyToolPolicyPipeline` with profile/global/agent/group/sandbox/subagent steps (`pi-tools.ts`).

### Error feedback loops and retry

- **Tool execution adapter**: `pi-tool-definition-adapter.ts` formats failures, param previews, and structured logging for execute errors (see `describeToolFailureInputs`, `normalizeToolExecutionResult` in file read).
- **`before_tool_call` hook**: Can **block** or require **approval** with async resolution (`pi-tools.before-tool-call.ts`).
- **Loop detection feedback**: Critical loop → blocked call with reason string returned to the model path via hook outcome (same file).
- **Outer run retries**: Tool failures alone do not automatically re-prompt; **model errors / overflow / failover** drive `runEmbeddedPiAgent`’s outer `while` loop (`run.ts`)—distinct from per-tool retry.

## Code References

```9:22:/Users/margishah/Agents Architecture/openclaw/src/agents/tools/common.ts
export type AgentToolWithMeta<TParameters extends TSchema, TResult> = AgentTool<
  TParameters,
  TResult
> & {
  ownerOnly?: boolean;
  displaySummary?: string;
};

// Cross-package tool registration still mixes concrete schema-typed tools with
// plugin/runtime factories that are effectively existential over params/details.
// oxlint-disable-next-line typescript/no-explicit-any
export type AnyAgentTool = AgentToolWithMeta<any, unknown>;
```

```86:112:/Users/margishah/Agents Architecture/openclaw/src/agents/tools/sessions-spawn-tool.ts
const SessionsSpawnToolSchema = Type.Object({
  task: Type.String(),
  label: Type.Optional(Type.String()),
  runtime: optionalStringEnum(SESSIONS_SPAWN_RUNTIMES),
  agentId: Type.Optional(Type.String()),
  resumeSessionId: Type.Optional(
    Type.String({
      description:
        'Resume an existing agent session by its ID (e.g. a Codex session UUID from ~/.codex/sessions/). Requires runtime="acp". The agent replays conversation history via session/load instead of starting fresh.',
    }),
  ),
  model: Type.Optional(Type.String()),
  thinking: Type.Optional(Type.String()),
  cwd: Type.Optional(Type.String()),
  runTimeoutSeconds: Type.Optional(Type.Number({ minimum: 0 })),
```

```933:970:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-embedded-runner/run/attempt.ts
      const { builtInTools, customTools } = splitSdkTools({
        tools: effectiveTools,
        sandboxEnabled: !!sandbox?.enabled,
      });

      // Add client tools (OpenResponses hosted tools) to customTools
      let clientToolCallDetected: { name: string; params: Record<string, unknown> } | null = null;
      const clientToolLoopDetection = resolveToolLoopDetectionConfig({
        cfg: params.config,
        agentId: sessionAgentId,
      });
      const clientToolDefs = clientTools
        ? toClientToolDefinitions(
            clientTools,
            (toolName, toolParams) => {
              clientToolCallDetected = { name: toolName, params: toolParams };
            },
            {
              agentId: sessionAgentId,
              sessionKey: sandboxSessionKey,
              sessionId: params.sessionId,
              runId: params.runId,
              loopDetection: clientToolLoopDetection,
            },
          )
        : [];

      const allCustomTools = [...customTools, ...clientToolDefs];

      ({ session } = await createAgentSession({
        // ...
        tools: builtInTools,
        customTools: allCustomTools,
```

```659:677:/Users/margishah/Agents Architecture/openclaw/src/agents/pi-tools.ts
  const normalized = subagentFiltered.map((tool) =>
    normalizeToolParameters(tool, {
      modelProvider: options?.modelProvider,
      modelId: options?.modelId,
      modelCompat: options?.modelCompat,
    }),
  );
  const withHooks = normalized.map((tool) =>
    wrapToolWithBeforeToolCallHook(tool, {
      agentId,
      sessionKey: options?.sessionKey,
      sessionId: options?.sessionId,
      runId: options?.runId,
      loopDetection: resolveToolLoopDetectionConfig({ cfg: options?.config, agentId }),
    }),
  );
```

```9:18:/Users/margishah/Agents Architecture/openclaw/src/agents/command/shared-types.ts
// Simplified tool definition for client-provided tools (OpenResponses hosted tools)
export type ClientToolDefinition = {
  type: "function";
  function: {
    name: string;
    description?: string;
    parameters?: Record<string, unknown>;
    /** Strict argument enforcement (Responses API). Propagated from the request. */
    strict?: boolean;
  };
};
```

## Implications

- **Forensics**: For tool failures, inspect **tool stream events**, **`pi-tool-definition-adapter`** redaction, and whether **`before_tool_call`** blocked or adjusted params (`adjustedParamsByToolCallId` in hook module).
- **Risk**: **Schema normalization** differences across providers can cause subtle “tool not found” or validation errors—always capture **normalized** schema logs (`logProviderToolSchemaDiagnostics` path in attempt imports).
- **Strength**: **Layered wrappers** (policy → normalize → hook → abort) keep a single execution chokepoint for security and observability.
