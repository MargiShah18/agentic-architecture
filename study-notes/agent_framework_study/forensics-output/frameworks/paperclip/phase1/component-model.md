# Paperclip — Phase 1: Component Model Analysis

## Summary

Paperclip favors **composition over deep inheritance**. **Agents** are configured rows (adapter type + JSON config); **adapters** are **standalone modules** registered in a **central registry** with optional **external plugin overrides**. **Plugins** (integrations) use **`definePlugin()`** and a **capability-gated host client** over **JSON-RPC**, not class hierarchies. **Dependency wiring** is primarily **factory functions** (`heartbeatService(db)`, `routineService(db, deps)`) and explicit parameters — not a DI container. **Configuration** is **hybrid**: Zod-validated instance config files/env, **DB-stored** per-agent `adapterConfig`, and **manifest-driven** plugin metadata.

## Base abstraction depth

| Area | Pattern | Depth |
|------|---------|-------|
| Adapters | `ServerAdapterModule`: `execute`, optional `sessionCodec`, `listSkills`, etc. | **Shallow interface** — one main `execute` entry |
| Agent record | Drizzle-inferred row + shared types | **Data-centric**, no `Agent` base class in runtime |
| Plugin worker | `PluginDefinition` + `PluginContext` clients | **Functional registration** inside `setup()` |

The adapter contract (`AdapterExecutionResult`, `AdapterSessionCodec`) lives in shared adapter-utils types — minimal surface for third-party adapters:

```64:95:paperclip/packages/adapter-utils/src/types.ts
export interface AdapterExecutionResult {
  exitCode: number | null;
  signal: string | null;
  timedOut: boolean;
  errorMessage?: string | null;
  errorCode?: string | null;
  errorMeta?: Record<string, unknown>;
  usage?: UsageSummary;
  /**
   * Legacy single session id output. Prefer `sessionParams` + `sessionDisplayId`.
   */
  sessionId?: string | null;
  sessionParams?: Record<string, unknown> | null;
  sessionDisplayId?: string | null;
  provider?: string | null;
  biller?: string | null;
  model?: string | null;
  billingType?: AdapterBillingType | null;
  costUsd?: number | null;
  resultJson?: Record<string, unknown> | null;
  runtimeServices?: AdapterRuntimeServiceReport[];
  summary?: string | null;
  clearSession?: boolean;
  question?: {
    prompt: string;
    choices: Array<{
      key: string;
      label: string;
      description?: string;
    }>;
  } | null;
}
```

## Dependency injection patterns

- **No IoC container**: services receive `db` and optional deps (e.g. `routineService(db, { heartbeat })`).
- **Registry lookup**: `getServerAdapter(agent.adapterType)` returns implementation at call time (`server/src/adapters/registry.ts`).
- **Context object for plugins**: `PluginContext` exposes `logger`, `events`, `jobs`, `config`, etc., constructed by the host (`packages/plugins/sdk` + server host services).

## Extension points and plugin system

### 1. Agent adapters (CLI / HTTP / gateway)

Builtins are registered as objects in `registry.ts`; **external adapters** merge via `buildExternalAdapters` at startup, with **pause/resume override** and **builtin fallback** retention:

```280:316:paperclip/server/src/adapters/registry.ts
export function registerServerAdapter(adapter: ServerAdapterModule): void {
  if (BUILTIN_ADAPTER_TYPES.has(adapter.type) && !builtinFallbacks.has(adapter.type)) {
    const existing = adaptersByType.get(adapter.type);
    if (existing) {
      builtinFallbacks.set(adapter.type, existing);
    }
  }
  adaptersByType.set(adapter.type, adapter);
}

export function unregisterServerAdapter(type: string): void {
  if (type === processAdapter.type || type === httpAdapter.type) return;
  if (builtinFallbacks.has(type)) {
    pausedOverrides.delete(type);
    const fallback = builtinFallbacks.get(type);
    if (fallback) {
      adaptersByType.set(type, fallback);
    }
    return;
  }
  if (BUILTIN_ADAPTER_TYPES.has(type)) {
    return;
  }
  adaptersByType.delete(type);
}

export function requireServerAdapter(type: string): ServerAdapterModule {
  const adapter = findActiveServerAdapter(type);
  if (!adapter) {
    throw new Error(`Unknown adapter type: ${type}`);
  }
  return adapter;
}

export function getServerAdapter(type: string): ServerAdapterModule {
  return findActiveServerAdapter(type) ?? processAdapter;
}
```

### 2. Integration plugins (`@paperclipai/plugin-sdk`)

Authoring entrypoint is **`definePlugin`**, documented as default export consumed by the host:

```1:47:paperclip/packages/plugins/sdk/src/define-plugin.ts
/**
 * `definePlugin` — the top-level helper for authoring a Paperclip plugin.
 *
 * Plugin authors call `definePlugin()` and export the result as the default
 * export from their worker entrypoint. The host imports the worker module,
 * calls `setup()` with a `PluginContext`, and from that point the plugin
 * responds to events, jobs, webhooks, and UI requests through the context.
 *
 * @see PLUGIN_SPEC.md §14.1 — Example SDK Shape
 *
 * @example
 * ```ts
 * // dist/worker.ts
 * import { definePlugin } from "@paperclipai/plugin-sdk";
 *
 * export default definePlugin({
 *   async setup(ctx) {
 *     ctx.logger.info("Linear sync plugin starting");
 *
 *     ctx.events.on("issue.created", async (event) => {
 *       const config = await ctx.config.get();
 *       await ctx.http.fetch(`https://api.linear.app/...`, {
 *         method: "POST",
 *         headers: { Authorization: `Bearer ${await ctx.secrets.resolve(config.apiKeyRef as string)}` },
 *         body: JSON.stringify({ title: event.payload.title }),
 *       });
 *     });
 *
 *     ctx.jobs.register("full-sync", async (job) => {
 *       ctx.logger.info("Running full-sync job", { runId: job.runId });
 *       // ... sync logic
 *     });
 *
 *     ctx.data.register("sync-health", async ({ companyId }) => {
 *       const state = await ctx.state.get({
 *         scopeKind: "company",
 *         scopeId: String(companyId),
 *         stateKey: "last-sync",
 *       });
 *       return { lastSync: state };
 *     });
 *   },
 * });
 * ```
 */
```

Protocol surface is **JSON-RPC 2.0** (`protocol.ts`) with typed method maps — extension is **RPC + manifest capabilities**, not subclassing the server.

### 3. UI plugins

SDK also exports UI bundle tooling (`@paperclipai/plugin-sdk/ui` per package README in `index.ts`); the repo contains bridge code under `ui/src/plugins/`.

## Configuration strategy

| Config class | Mechanism |
|--------------|-----------|
| Instance / deployment | `config-schema.ts` (Zod), file + env |
| Agent | DB `adapterConfig` validated partially via Zod on API (`adapterConfigSchema` as `z.record(z.unknown())` with `env` refine) |
| Plugin | Manifest validation via shared `validators/plugin.ts` (Zod); worker `validateConfig` RPC |
| Execution workspace | Feature flag + issue/project policy merged in `heartbeat.ts` (`enableIsolatedWorkspaces`, `resolveExecutionWorkspaceMode`) |

**Hybrid summary**: operators use **config files** for server topology; **operators + UI** mutate **DB JSON** for agents; plugins ship **code + manifest**.

## Implications

1. **Extension without forking**: external adapters and plugins are first-class; overrides for builtins are explicitly supported with rollback (`builtinFallbacks`).
2. **Testing story**: SDK exports `createTestHarness` — aligns with **harness over mocking container**.
3. **Consistency burden**: `adapterConfig` is only partially schema-bound (`unknown` record); complex adapters rely on documentation + adapter-local parsing.
4. **Security model**: plugins are **separate processes** with RPC — policy enforcement lives in host handlers (`plugin-host-services`, capability checks), not in abstract classes.
