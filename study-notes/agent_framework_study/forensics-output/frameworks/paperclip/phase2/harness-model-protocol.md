# Paperclip — Phase 2: Harness–Model Protocol

## Summary

The **harness–model boundary** is **adapter-specific**. Local adapters overwhelmingly use **process IPC**: **stdin carries the composed text prompt**; **stdout carries provider-specific streams** (e.g. Claude **`stream-json`**). There is **no single wire format** like “always OpenAI Chat Completions” in the server. **Tool call encoding** is **parsed from provider output** into **`TranscriptEntry`** for UI/logging, not produced by a shared serializer in the heartbeat. **Multi-provider** support is implemented as **separate adapter packages** behind `ServerAdapterModule`, plus a **custom WebSocket JSON-RPC-style protocol** for **OpenClaw gateway**. **Agentic primitives** include **env-injected context** (`PAPERCLIP_*`), **session resume flags**, **session handoff markdown**, **wake/resume prompt sections**, and optional **`AdapterExecutionResult.question`** for interactive pauses.

## Detailed Analysis

### Message wire format

| Adapter class | Wire shape |
|---------------|------------|
| **Claude local** | CLI: `--print -` with **stdin prompt**; `--output-format stream-json` (`claude-local/src/server/execute.ts` 437–438, 487–491). Not OpenAI-compatible JSON bodies from the server. |
| **HTTP generic** | **`application/json`** POST with `{ ...payloadTemplate, agentId, runId, context }` (`server/src/adapters/http/execute.ts` 12–26). Contract is **deployment-defined**, not framework-fixed. |
| **OpenClaw gateway** | **WebSocket frames**: typed `req` / `res` / `event` objects with `PROTOCOL_VERSION` and auth headers (`openclaw-gateway/src/server/execute.ts` 39–88, 88). |

### Tool call encoding / decoding

- **Decoding** happens in **per-adapter stdout parsers** (e.g. Cursor `parseAssistantMessage` handling `type === "tool_call"` / `tool_result` in `cursor-local/src/ui/parse-stdout.ts` 134–154).
- **Claude** uses aggregated **`parseClaudeStreamJson`** on the full stdout (`claude-local/src/server/execute.ts` 497–498).
- **Encoding** (sending tool definitions to the model) is **inside the provider CLI**, not emitted by Paperclip server code in the heartbeat path.

### Streaming protocol

- **Claude**: `--output-format stream-json` implies **line/JSON event stream** semantics consumed after process exit in `parseClaudeStreamJson` (same execute module).
- **Run logging**: `onLog` streams stdout/stderr chunks to **run log store** + **live events** (`heartbeat.ts` 2794–2824 region).
- **OpenClaw**: persistent **WS** with **event frames** (`openclaw-gateway` types `GatewayEventFrame` 57–62) and **pending request timers** (`64–69`).

### Multi-provider abstraction strategy

- **Interface**: all adapters implement the same **`AdapterExecutionContext` → `AdapterExecutionResult`** contract (`adapter-utils/src/types.ts` 115–125, 64–95).
- **Implementation**: **one package per provider** under `packages/adapters/*` plus **registry selection** (`getServerAdapter`).
- **Auth / billing metadata**: returned heterogeneously (`provider`, `biller`, `billingType`, `model` on `AdapterExecutionResult`).

This is **polymorphism by adapter module**, not a unified HTTP client to multiple chat APIs from the server.

### Agentic primitives

| Primitive | Mechanism |
|-----------|-----------|
| **System / instructions** | Claude `--append-system-prompt-file` (`claude-local` 447–448); other CLIs analogous. |
| **Scratchpad** | **No named scratchpad object** in server types; closest is **`paperclipSessionHandoffMarkdown`** + free-form **`context` snapshot** persisted on runs. |
| **Interrupts / HITL** | `AdapterExecutionResult.question` with structured choices (`adapter-utils/src/types.ts` 87–94); product layer can surface this as a pause (outside adapter execute). |
| **Session control** | `--resume`, `clearSession`, session params (`claude-local` 395–404, 574–598). |
| **Wake context** | `PAPERCLIP_WAKE_*` env vars and JSON payload (`buildClaudeRuntimeConfig` 160–205). |

## Code References

```115:125:paperclip/packages/adapter-utils/src/types.ts
export interface AdapterExecutionContext {
  runId: string;
  agent: AdapterAgent;
  runtime: AdapterRuntime;
  config: Record<string, unknown>;
  context: Record<string, unknown>;
  onLog: (stream: "stdout" | "stderr", chunk: string) => Promise<void>;
  onMeta?: (meta: AdapterInvocationMeta) => Promise<void>;
  onSpawn?: (meta: { pid: number; startedAt: string }) => Promise<void>;
  authToken?: string;
}
```

```103:113:paperclip/packages/adapter-utils/src/types.ts
export interface AdapterInvocationMeta {
  adapterType: string;
  command: string;
  cwd?: string;
  commandArgs?: string[];
  commandNotes?: string[];
  env?: Record<string, string>;
  prompt?: string;
  promptMetrics?: Record<string, number>;
  context?: Record<string, unknown>;
}
```

```437:451:paperclip/packages/adapters/claude-local/src/server/execute.ts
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
    if (effectiveInstructionsFilePath) {
      args.push("--append-system-prompt-file", effectiveInstructionsFilePath);
    }
    args.push("--add-dir", skillsDir);
    if (extraArgs.length > 0) args.push(...extraArgs);
    return args;
  };
```

```4:26:paperclip/server/src/adapters/http/execute.ts
export async function execute(ctx: AdapterExecutionContext): Promise<AdapterExecutionResult> {
  const { config, runId, agent, context } = ctx;
  const url = asString(config.url, "");
  if (!url) throw new Error("HTTP adapter missing url");

  const method = asString(config.method, "POST");
  const timeoutMs = asNumber(config.timeoutMs, 0);
  const headers = parseObject(config.headers) as Record<string, string>;
  const payloadTemplate = parseObject(config.payloadTemplate);
  const body = { ...payloadTemplate, agentId: agent.id, runId, context };

  const controller = new AbortController();
  const timer = timeoutMs > 0 ? setTimeout(() => controller.abort(), timeoutMs) : null;

  try {
    const res = await fetch(url, {
      method,
      headers: {
        "content-type": "application/json",
        ...headers,
      },
      body: JSON.stringify(body),
      ...(timer ? { signal: controller.signal } : {}),
    });
```

```39:55:paperclip/packages/adapters/openclaw-gateway/src/server/execute.ts
type GatewayRequestFrame = {
  type: "req";
  id: string;
  method: string;
  params?: unknown;
};

type GatewayResponseFrame = {
  type: "res";
  id: string;
  ok: boolean;
  payload?: unknown;
  error?: {
    code?: unknown;
    message?: unknown;
  };
};
```

## Implications

1. **Interop testing** cannot assume **one JSON schema** for “the model”; each adapter needs **contract tests against its CLI/gateway version**.
2. **Observability** should treat **`AdapterInvocationMeta`** (prompt metrics, args, redacted env) as the **harness-side audit record**, separate from provider-native logs.
3. **Adding a new provider** means a **new `ServerAdapterModule`** (and likely new stdout parser types), not a config-only switch on a shared chat client.
