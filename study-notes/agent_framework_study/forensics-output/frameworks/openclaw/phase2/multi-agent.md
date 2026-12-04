# OpenClaw — Phase 2: Multi-Agent Analysis

## Summary

OpenClaw implements **hierarchical multi-agent behavior** primarily through **subagents**: separate **session keys** and **lanes** (`AGENT_LANE_SUBAGENT`, nested agent lane) with a **registry** of parent/child runs (`subagent-registry*`, `subagent-control.ts`). **Spawning** is **tool-driven** (`sessions_spawn` / `spawnSubagentDirect`) and optionally **ACP-backed** for external runtimes. **Coordination** resembles a **supervisor tree**: a main (or controller) session may spawn and **control** child runs (list/kill/steer) when policy allows. **Cross-agent messaging** is configurable (`tools.agentToAgent` in Zod schema). There is **no generic peer-to-peer agent market** in core—peers interact via **shared tools** (sessions, messaging) and **gateway RPC**, not a distributed blackboard API.

## Detailed Analysis

### Coordination model

- **Supervisor / tree**: `resolveSubagentController` distinguishes main vs subagent caller; subagents may have `controlScope: "children" | "none"` derived from stored capabilities (`subagent-control.ts`).
- **Pipeline**: Channel auto-reply pipeline can **enqueue follow-ups** and **steer** embedded runs (Phase 1 `agent-runner.ts` / queue semantics)—orchestration around a **single primary agent** per session rather than equal peers.
- **Market / auction**: **Not evidenced** in reviewed modules.

### Handoff mechanisms

| Style | Evidence |
|-------|----------|
| **Explicit (tool)** | `sessions_spawn` tool parameters (`task`, `runtime`, `agentId`, `model`, `thread`, `mode`, `streamTo`, …) choose subagent vs ACP (`sessions-spawn-tool.ts`). |
| **Router-based** | Channel dispatch + session key routing (Phase 1 ingress); not a dedicated LLM router agent in core. |
| **Implicit** | Same gateway `agent` RPC with different `sessionKey` / `inputProvenance` (e.g. nested `runAgentStep` uses `inter_session` provenance—`agents/tools/agent-step.ts` from search). |

### State sharing patterns

- **Blackboard-like**: **Session transcript + session store** (`SessionEntry`) hold authoritative per-session state; subagents use **distinct child session keys** but can inherit workspace/sandbox policy from spawn parameters.
- **Message passing**: **Gateway `agent` method**, **`callGateway` from tools**, and **events** (`emitAgentEvent`) provide async signals to UI/automation.
- **Hybrid**: **Parent streaming** option for ACP spawn (`streamTo: "parent"`) suggests parent can observe child stream targets (`sessions-spawn-tool.ts` constants).

### Communication protocol

- **Control plane**: `subagent-control.ts` functions list/kill/cascade kill, steer rate limits, and gateway calls—**imperative RPC + in-memory registry**, not CRDT/shared log for agents.
- **Data plane**: Normal **chat/tool transcript** per session; `registerSubagentRun` links parent run id to child session (`sessions-spawn-tool.ts` import).

### Loop prevention

- **Per-session serialization**: Phase 1 documented per-session lanes preventing interleaved tool/history races.
- **Tool-loop detection**: Applies to **all** wrapped tools including nested/client tools (shared `loopDetection` config).
- **Steer / duplicate messaging guards**: `subscribeEmbeddedPiSession` tracks messaging tool sends to avoid duplicate user-visible replies (overlaps with UX loops).
- **Subagent kill**: `killSubagentRun` clears queues and aborts embedded run (`subagent-control.ts`).

## Code References

```83:110:/Users/margishah/Agents Architecture/openclaw/src/agents/subagent-control.ts
export function resolveSubagentController(params: {
  cfg: OpenClawConfig;
  agentSessionKey?: string;
}): ResolvedSubagentController {
  const { mainKey, alias } = resolveMainSessionAlias(params.cfg);
  const callerRaw = params.agentSessionKey?.trim() || alias;
  const callerSessionKey = resolveInternalSessionKey({
    key: callerRaw,
    alias,
    mainKey,
  });
  if (!isSubagentSessionKey(callerSessionKey)) {
    return {
      controllerSessionKey: callerSessionKey,
      callerSessionKey,
      callerIsSubagent: false,
      controlScope: "children",
    };
  }
  const capabilities = resolveStoredSubagentCapabilities(callerSessionKey, {
    cfg: params.cfg,
  });
  return {
    controllerSessionKey: callerSessionKey,
    callerSessionKey,
    callerIsSubagent: true,
    controlScope: capabilities.controlScope,
  };
}
```

```140:185:/Users/margishah/Agents Architecture/openclaw/src/agents/subagent-control.ts
async function killSubagentRun(params: {
  cfg: OpenClawConfig;
  entry: SubagentRunRecord;
  cache: Map<string, Record<string, SessionEntry>>;
}): Promise<{ killed: boolean; sessionId?: string }> {
  if (params.entry.endedAt) {
    return { killed: false };
  }
  const childSessionKey = params.entry.childSessionKey;
  const resolved = resolveSessionEntryForKey({
    cfg: params.cfg,
    key: childSessionKey,
    cache: params.cache,
  });
  const sessionId = resolved.entry?.sessionId;
  const aborted = sessionId ? abortEmbeddedPiRun(sessionId) : false;
  const cleared = clearSessionQueues([childSessionKey, sessionId]);
```

```886:892:/Users/margishah/Agents Architecture/openclaw/src/config/zod-schema.agent-runtime.ts
    agentToAgent: z
      .object({
        enabled: z.boolean().optional(),
        allow: z.array(z.string()).optional(),
      })
      .strict()
      .optional(),
```

```86:112:/Users/margishah/Agents Architecture/openclaw/src/agents/tools/sessions-spawn-tool.ts
const SessionsSpawnToolSchema = Type.Object({
  task: Type.String(),
  label: Type.Optional(Type.String()),
  runtime: optionalStringEnum(SESSIONS_SPAWN_RUNTIMES),
  agentId: Type.Optional(Type.String()),
  // ...
  thread: Type.Optional(Type.Boolean()),
  mode: optionalStringEnum(SUBAGENT_SPAWN_MODES),
  cleanup: optionalStringEnum(["delete", "keep"] as const),
  sandbox: optionalStringEnum(SESSIONS_SPAWN_SANDBOX_MODES),
  streamTo: optionalStringEnum(SESSIONS_SPAWN_ACP_STREAM_TARGETS),
  lightContext: Type.Optional(
    Type.Boolean({
      description:
        "When true, spawned subagent runs use lightweight bootstrap context. Only applies to runtime='subagent'.",
    }),
  ),
```

```814:832:/Users/margishah/Agents Architecture/openclaw/src/config/zod-schema.agent-runtime.ts
    subagents: z
      .object({
        allowAgents: z.array(z.string()).optional(),
        model: z
          .union([
            z.string(),
            z
              .object({
                primary: z.string().optional(),
                fallbacks: z.array(z.string()).optional(),
              })
              .strict(),
          ])
          .optional(),
        thinking: z.string().optional(),
        requireAgentId: z.boolean().optional(),
      })
      .strict()
      .optional(),
```

## Implications

- **Forensics**: Attribute multi-agent issues to **session key** (main vs subagent), **lane**, **`registerSubagentRun` linkage**, and **spawn runtime** (`subagent` vs `acp`).
- **Risk**: **In-memory registries** for subagent runs can desync from persisted session store after crashes—validate **run records** against **session files**.
- **Strength**: **Explicit spawn tool + supervisor controls** yield predictable ownership semantics compared to implicit swarm routing.
