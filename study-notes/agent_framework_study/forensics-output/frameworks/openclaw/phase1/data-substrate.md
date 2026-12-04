# OpenClaw — Phase 1: Data Substrate Analysis

## Summary

OpenClaw uses a **hybrid typing model**: large, hand-authored TypeScript types describe the conceptual shape of configuration and session records, while **Zod** provides runtime validation, coercion, and plugin-specific JSON Schema checks at boundaries. Persistent state splits into **JSON** (atomic writes for config and registries) and **JSONL** transcripts managed through a `SessionManager` abstraction with guards and idempotency hooks. Mutability is typical of a Node service: in-memory singletons hold ephemeral run state; on-disk objects are **re-read and re-written** rather than relying on immutability guarantees at the type level.

## Detailed Analysis

### Typing strategy

- **Config surface**: `OpenClawConfig` is a structured TypeScript type composed from domain modules (`types.openclaw.ts` aggregates channels, gateway, plugins, etc.).
- **Runtime validation**: The monolithic `OpenClawSchema` (built in `zod-schema.ts` from sub-schemas) is applied via `OpenClawSchema.safeParse` inside `validateConfigObjectRaw`, producing either a typed `OpenClawConfig` or structured validation issues.
- **Per-surface Zod**: Session store reads use a `z.record(z.string(), z.unknown())` cast to `SessionEntry` for tolerant parsing; sandbox registries use stricter `z.object` / `.passthrough()` patterns to accept forward-compatible fields.
- **Plugins**: Additional validation paths invoke JSON Schema validation for plugin `configSchema` when plugins are enabled or have config entries (`validateConfigObjectRawWithPlugins` path in `validation.ts`).

### Core data primitives and mutability

- **Session metadata** (`SessionEntry`): A wide optional-field record tracking lifecycle, overrides, queue settings, compaction, subagent linkage, and abort cutoffs. TypeScript does not enforce immutability; callers merge and persist updated snapshots.
- **Session transcript**: Logical append-only **JSONL** per session file, with comments in gateway code warning against raw appends that break parent chains—`SessionManager` is the supported mutation API.
- **Global run/event state**: Agent events use a `globalThis`-backed singleton holding `Map`/`Set` structures for sequencing and listeners—explicitly mutable and sweepable for TTL cleanup.

### Serialization patterns

- **JSON config**: User-facing config is parsed with **JSON5** (`parseConfigJson5` / `io.ts` stack), not plain JSON, allowing richer authoring.
- **Atomic JSON writes**: `writeJsonAtomic` writes to a temp file, `fsync`, then replaces the target (with Windows-specific fallback), reducing torn writes for stores and registries.
- **Best-effort JSON reads**: `readJsonFile` returns `null` on any parse/read failure; session store read path returns `{}` on empty or invalid files—**fail-open** for availability, **fail-closed** for strict registry modes where applicable.
- **Zod helpers**: `safeParseJsonWithSchema` wraps `JSON.parse` + `schema.safeParse` and returns `null` on failure—used for store/registry ingestion.

### State shape and lifecycle

- **Gateway ownership**: Documented pattern (see `docs/concepts/session.md`) places canonical session state under `~/.openclaw/agents/<agentId>/sessions/` as `sessions.json` plus per-session `.jsonl` transcripts; UI clients observe via the gateway.
- **Session init**: `initSessionState` in `auto-reply/reply/session.ts` resolves keys, bindings, store paths, and merges persisted fields into a new `sessionEntry` snapshot—clear **load → merge → persist** lifecycle.
- **Transcript lifecycle**: `SessionManager.open` + `appendMessage` paths emit `emitSessionTranscriptUpdate` for subscribers; `installSessionToolResultGuard` monkey-patches `appendMessage` to enforce tool-result invariants before persistence.
- **Compaction / maintenance**: Session types include compaction references and maintenance-oriented fields; configuration supports `session.maintenance` modes (documented separately from this substrate review).

## Code References

```1:14:/Users/margishah/Agents Architecture/openclaw/src/utils/zod-parse.ts
import type { ZodType } from "zod";

export function safeParseWithSchema<T>(schema: ZodType<T>, value: unknown): T | null {
  const parsed = schema.safeParse(value);
  return parsed.success ? parsed.data : null;
}

export function safeParseJsonWithSchema<T>(schema: ZodType<T>, raw: string): T | null {
  try {
    return safeParseWithSchema(schema, JSON.parse(raw));
  } catch {
    return null;
  }
}
```

```6:21:/Users/margishah/Agents Architecture/openclaw/src/config/sessions/store-read.ts
const SessionStoreSchema = z.record(z.string(), z.unknown()) as z.ZodType<
  Record<string, SessionEntry | undefined>
>;

export function readSessionStoreReadOnly(
  storePath: string,
): Record<string, SessionEntry | undefined> {
  try {
    const raw = fs.readFileSync(storePath, "utf-8");
    if (!raw.trim()) {
      return {};
    }
    return safeParseJsonWithSchema(SessionStoreSchema, raw) ?? {};
  } catch {
    return {};
  }
}
```

```38:49:/Users/margishah/Agents Architecture/openclaw/src/infra/json-files.ts
export async function writeJsonAtomic(
  filePath: string,
  value: unknown,
  options?: { mode?: number; trailingNewline?: boolean; ensureDirMode?: number },
) {
  const text = JSON.stringify(value, null, 2);
  await writeTextAtomic(filePath, text, {
    mode: options?.mode,
    ensureDirMode: options?.ensureDirMode,
    appendTrailingNewline: options?.trailingNewline,
  });
}
```

```572:625:/Users/margishah/Agents Architecture/openclaw/src/config/validation.ts
export function validateConfigObjectRaw(
  raw: unknown,
): { ok: true; config: OpenClawConfig } | { ok: false; issues: ConfigValidationIssue[] } {
  const policyIssues = collectUnsupportedSecretRefPolicyIssues(raw);
  const legacyIssues = findLegacyConfigIssues(
    raw,
    raw,
    listPluginDoctorLegacyConfigRules({ pluginIds: collectRelevantDoctorPluginIds(raw) }),
  );
  if (legacyIssues.length > 0) {
    return {
      ok: false,
      issues: legacyIssues.map((iss) => ({
        path: iss.path,
        message: iss.message,
      })),
    };
  }
  const validated = OpenClawSchema.safeParse(raw);
  if (!validated.success) {
    const schemaIssues = validated.error.issues.map((issue) => mapZodIssueToConfigIssue(issue));
    return {
      ok: false,
      issues: mergeUnsupportedMutableSecretRefIssues(policyIssues, schemaIssues),
    };
  }
  if (policyIssues.length > 0) {
    return { ok: false, issues: policyIssues };
  }
  const validatedConfig = validated.data as OpenClawConfig;
  // ... duplicate agent dirs, avatar, tailscale checks ...
  return {
    ok: true,
    config: validatedConfig,
  };
}
```

```111:153:/Users/margishah/Agents Architecture/openclaw/src/config/sessions/types.ts
export type SessionEntry = {
  lastHeartbeatText?: string;
  lastHeartbeatSentAt?: number;
  heartbeatIsolatedBaseSessionKey?: string;
  heartbeatTaskState?: Record<string, number>;
  sessionId: string;
  updatedAt: number;
  sessionFile?: string;
  spawnedBy?: string;
  spawnedWorkspaceDir?: string;
  parentSessionKey?: string;
  forkedFromParent?: boolean;
  spawnDepth?: number;
  subagentRole?: "orchestrator" | "leaf";
  subagentControlScope?: "children" | "none";
  systemSent?: boolean;
  abortedLastRun?: boolean;
  startedAt?: number;
  endedAt?: number;
  runtimeMs?: number;
  status?: "running" | "done" | "failed" | "killed" | "timeout";
  abortCutoffMessageSid?: string;
  abortCutoffTimestamp?: number;
  // ... additional session fields ...
};
```

```102:115:/Users/margishah/Agents Architecture/openclaw/src/gateway/server-methods/chat-transcript-inject.ts
  try {
    // IMPORTANT: Use SessionManager so the entry is attached to the current leaf via parentId.
    // Raw jsonl appends break the parent chain and can hide compaction summaries from context.
    const sessionManager = SessionManager.open(params.transcriptPath);
    const messageId = sessionManager.appendMessage(messageBody);
    emitSessionTranscriptUpdate({
      sessionFile: params.transcriptPath,
      message: messageBody,
      messageId,
    });
    return { ok: true, messageId, message: messageBody };
  } catch (err) {
    return { ok: false, error: formatErrorMessage(err) };
  }
```

## Implications

- **Strengths**: Clear separation between **authoring-time** flexibility (JSON5), **load-time** validation (Zod + legacy/policy passes), and **durable-write** safety (atomic JSON). Transcript integrity is explicitly centralized on `SessionManager`, which is the right choke point for compaction and tool-call invariants.
- **Risks**: Tolerant session store parsing (`unknown` values) means **corrupt or unexpected fields can flow** until a stricter write path materializes them; operators depend on downstream code treating entries defensively. Global singleton state for events/command queues complicates horizontal scaling unless externalized.
- **Forensics angle**: For incident reconstruction, prioritize **`sessions.json` + `*.jsonl` + config audit trails** (`io.audit` family) over in-memory maps, which are intentionally ephemeral.
