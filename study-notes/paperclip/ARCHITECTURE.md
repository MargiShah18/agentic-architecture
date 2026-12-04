# Paperclip — Deep Architecture Reference

A comprehensive technical architecture document for the Paperclip control plane, covering system design, data flow, component interactions, and internal mechanics.

---

## Table of Contents

1. [High-Level System Architecture](#1-high-level-system-architecture)
2. [Repository Structure Map](#2-repository-structure-map)
3. [Monorepo Package Dependency Graph](#3-monorepo-package-dependency-graph)
4. [Server Architecture](#4-server-architecture)
5. [Request Lifecycle](#5-request-lifecycle)
6. [Database Architecture](#6-database-architecture)
7. [The Heartbeat Engine — Agent Execution Pipeline](#7-the-heartbeat-engine--agent-execution-pipeline)
8. [Adapter System Architecture](#8-adapter-system-architecture)
9. [Authentication and Authorization](#9-authentication-and-authorization)
10. [Task Lifecycle and State Machine](#10-task-lifecycle-and-state-machine)
11. [Agent State Machine](#11-agent-state-machine)
12. [Cost and Budget Enforcement Pipeline](#12-cost-and-budget-enforcement-pipeline)
13. [Real-Time Event System](#13-real-time-event-system)
14. [UI Architecture](#14-ui-architecture)
15. [Plugin System Architecture](#15-plugin-system-architecture)
16. [Company Portability System](#16-company-portability-system)
17. [Routine and Scheduling System](#17-routine-and-scheduling-system)
18. [Secret Management](#18-secret-management)
19. [Deployment Modes](#19-deployment-modes)
20. [Background Processing](#20-background-processing)

---

## 1. High-Level System Architecture

Paperclip follows a **control plane / execution plane** separation. The control plane (this software) orchestrates; the execution plane (AI agents) performs work.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         PAPERCLIP CONTROL PLANE                        │
│                                                                        │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐  │
│  │   React Board UI │◄──►│  Express REST API │◄──►│   PostgreSQL DB  │  │
│  │   (Vite + React  │    │  (Node.js Server) │    │  (Embedded or    │  │
│  │    Router + RQ)  │    │                   │    │   External)      │  │
│  └──────────────────┘    └────────┬──────────┘    └──────────────────┘  │
│                                   │                                     │
│                          ┌────────┴────────┐                           │
│                          │  WebSocket (WS)  │                          │
│                          │  Live Events     │                          │
│                          └────────┬────────┘                           │
│                                   │                                     │
│  ┌──────────────────┐    ┌────────┴────────┐    ┌──────────────────┐  │
│  │   Scheduler /    │───►│ Heartbeat Engine │───►│  Adapter Registry│  │
│  │   Timer Loop     │    │ (Run Lifecycle)  │    │  (Built-in +     │  │
│  └──────────────────┘    └─────────────────┘    │   External)      │  │
│                                                  └────────┬─────────┘  │
│                                                           │            │
└───────────────────────────────────────────────────────────┼────────────┘
                                                            │
                          ┌─────────────────────────────────┼───────────┐
                          │         EXECUTION PLANE          │           │
                          │                                  ▼           │
                          │  ┌──────────┐ ┌──────────┐ ┌──────────┐    │
                          │  │ Claude   │ │  Codex   │ │ OpenClaw │    │
                          │  │ Code CLI │ │   CLI    │ │ Gateway  │    │
                          │  └──────────┘ └──────────┘ └──────────┘    │
                          │  ┌──────────┐ ┌──────────┐ ┌──────────┐    │
                          │  │  Cursor  │ │  Gemini  │ │  Custom  │    │
                          │  │  Agent   │ │   CLI    │ │ Process  │    │
                          │  └──────────┘ └──────────┘ └──────────┘    │
                          └─────────────────────────────────────────────┘
```

### Layer Responsibilities

| Layer | Responsibility | Never Does |
|---|---|---|
| **Board UI** | Visualization, user interaction, company management | Direct DB access, agent execution |
| **REST API** | Request validation, business logic, data access, auth | Agent execution (delegates to adapters) |
| **Heartbeat Engine** | Run lifecycle, context assembly, adapter dispatch | Business logic outside of run management |
| **Adapter Registry** | Adapter resolution, external adapter loading | Persistence (delegates back to services) |
| **Adapters** | Process spawning, HTTP calls, transcript capture | Company/task management logic |
| **PostgreSQL** | Data persistence, transactional guarantees | Business rules (enforced in server) |

---

## 2. Repository Structure Map

```
paperclip/
├── server/                          # Express API server + orchestration
│   └── src/
│       ├── index.ts                 # Entry point — startServer()
│       ├── app.ts                   # Express app composition
│       ├── config.ts                # Runtime configuration loader
│       ├── routes/                  # HTTP route handlers (one per domain)
│       │   ├── health.ts
│       │   ├── companies.ts
│       │   ├── agents.ts
│       │   ├── issues.ts
│       │   ├── projects.ts
│       │   ├── goals.ts
│       │   ├── approvals.ts
│       │   ├── costs.ts
│       │   ├── routines.ts
│       │   ├── secrets.ts
│       │   ├── activity.ts
│       │   ├── dashboard.ts
│       │   ├── plugins.ts
│       │   ├── adapters.ts
│       │   ├── access.ts
│       │   └── ...
│       ├── services/                # Business logic layer
│       │   ├── heartbeat.ts         # Core agent execution engine
│       │   ├── companies.ts
│       │   ├── agents.ts
│       │   ├── issues.ts
│       │   ├── budgets.ts
│       │   ├── routines.ts
│       │   ├── secrets.ts
│       │   ├── plugin-*.ts          # Plugin subsystem services
│       │   └── ...
│       ├── adapters/                # Adapter registry + runtime bridge
│       │   ├── registry.ts          # Built-in + external adapter registry
│       │   ├── plugin-loader.ts     # External adapter package loading
│       │   ├── process/             # Generic process adapter
│       │   └── http/                # Generic HTTP adapter
│       ├── middleware/              # Express middleware
│       │   ├── auth.ts              # Actor identification
│       │   ├── board-mutation-guard.ts
│       │   ├── error-handler.ts
│       │   ├── logger.ts
│       │   └── validate.ts
│       ├── auth/                    # Better Auth integration
│       ├── realtime/                # WebSocket live events
│       ├── storage/                 # File/asset storage providers
│       ├── secrets/                 # Secret encryption providers
│       └── telemetry.ts
│
├── ui/                              # React board UI (Vite)
│   └── src/
│       ├── main.tsx                 # Entry + providers
│       ├── App.tsx                  # Route definitions
│       ├── api/                     # HTTP client modules (one per domain)
│       ├── pages/                   # Page-level components
│       ├── components/              # Reusable UI components
│       │   └── ui/                  # Radix-style design system primitives
│       ├── context/                 # React Context providers
│       ├── lib/                     # Utilities, query keys, routing
│       └── plugins/                 # Plugin UI bridge
│
├── packages/
│   ├── db/                          # Database schema + migrations
│   │   └── src/
│   │       ├── schema/              # Drizzle table definitions
│   │       │   ├── companies.ts
│   │       │   ├── agents.ts
│   │       │   ├── issues.ts
│   │       │   ├── heartbeat-runs.ts
│   │       │   ├── plugins.ts
│   │       │   └── ...
│   │       ├── migrations/          # Numbered SQL migration files
│   │       ├── client.ts            # createDb() + migration runner
│   │       └── index.ts             # Package exports
│   │
│   ├── shared/                      # Shared types + validators + constants
│   │   └── src/
│   │       ├── constants.ts         # Status enums, adapter types, etc.
│   │       ├── api.ts               # API path constants
│   │       ├── config-schema.ts     # PaperclipConfig Zod schema
│   │       ├── adapter-type.ts      # Adapter type schema
│   │       ├── types/               # DTO type definitions
│   │       └── validators/          # Zod request body schemas
│   │
│   ├── adapter-utils/               # Shared adapter utilities
│   │   └── src/
│   │       ├── types.ts             # ServerAdapterModule, execution types
│   │       ├── session-compaction.ts # Session management policies
│   │       ├── server-utils.ts      # Process spawn helpers, skill sync
│   │       ├── billing.ts           # Cost inference utilities
│   │       └── log-redaction.ts     # Path redaction in transcripts
│   │
│   ├── adapters/                    # Agent adapter packages
│   │   ├── claude-local/            # Claude Code adapter
│   │   ├── codex-local/             # Codex CLI adapter
│   │   ├── cursor-local/            # Cursor IDE adapter
│   │   ├── gemini-local/            # Gemini CLI adapter
│   │   ├── opencode-local/          # OpenCode adapter
│   │   ├── pi-local/                # Pi CLI adapter
│   │   └── openclaw-gateway/        # OpenClaw HTTP gateway adapter
│   │
│   └── plugins/                     # Plugin system
│       ├── sdk/                     # @paperclipai/plugin-sdk
│       ├── create-paperclip-plugin/ # Plugin scaffolding CLI
│       └── examples/               # Example plugins
│
├── cli/                             # paperclipai CLI package
├── doc/                             # Internal documentation
├── scripts/                         # Dev runner, release, smoke tests
├── tests/                           # E2E + release smoke (Playwright)
└── evals/                           # Promptfoo evaluations
```

---

## 3. Monorepo Package Dependency Graph

```
                    ┌────────────────────┐
                    │    @paperclipai/    │
                    │      shared         │
                    │  (types, constants, │
                    │   validators, API)  │
                    └─────────┬──────────┘
                              │
              ┌───────────────┼────────────────────┐
              │               │                    │
              ▼               ▼                    ▼
   ┌──────────────────┐ ┌──────────────┐  ┌──────────────────┐
   │  @paperclipai/   │ │ @paperclipai/│  │  @paperclipai/   │
   │       db         │ │ adapter-utils│  │   plugin-sdk     │
   │ (schema, client, │ │ (types, spawn│  │ (definePlugin,   │
   │  migrations)     │ │  helpers)    │  │  runWorker, RPC) │
   └────────┬─────────┘ └──────┬───────┘  └────────┬─────────┘
            │                  │                    │
            │         ┌───────┴────────┐           │
            │         │ Adapter Packages│           │
            │         │ (claude-local,  │           │
            │         │  codex-local,   │           │
            │         │  cursor, etc.)  │           │
            │         └───────┬────────┘           │
            │                 │                    │
            ▼                 ▼                    ▼
   ┌──────────────────────────────────────────────────────┐
   │                  @paperclipai/server                  │
   │          (Express API + Heartbeat Engine +            │
   │           Adapter Registry + Plugin Host)             │
   └──────────────────────┬───────────────────────────────┘
                          │
                          ▼
                ┌──────────────────┐
                │  @paperclipai/ui │
                │  (React Board,   │
                │   served by      │
                │   server in dev) │
                └──────────────────┘
```

### Package Contract Rules

When changing behavior, all affected layers must be updated synchronously:

```
Schema change in packages/db
        │
        ├──► Update types/validators in packages/shared
        │
        ├──► Update route handlers + services in server/
        │
        ├──► Update API clients + pages in ui/
        │
        └──► Update affected adapters if adapter contract changes
```

---

## 4. Server Architecture

### Boot Sequence

```
startServer()
    │
    ├─ 1. loadConfig()
    │     Read ~/.paperclip/instances/<id>/config.json
    │     Merge env vars, CLI flags
    │
    ├─ 2. initTelemetry()
    │
    ├─ 3. Database Setup
    │     ├─ DATABASE_URL set? → Use external Postgres
    │     └─ DATABASE_URL unset? → Start embedded Postgres
    │           ├─ Pick free port
    │           ├─ Ensure 'paperclip' database exists
    │           └─ Apply pending migrations
    │
    ├─ 4. createDb(connectionString)
    │     Returns Drizzle ORM client with full schema
    │
    ├─ 5. Auth Setup
    │     ├─ local_trusted → Seed synthetic board user
    │     └─ authenticated → Wire Better Auth (OAuth, sessions)
    │
    ├─ 6. createApp(db, options)
    │     ├─ Express middleware pipeline (see §5)
    │     ├─ Mount domain route handlers
    │     ├─ Mount plugin subsystem
    │     ├─ Mount adapter management routes
    │     ├─ Serve UI (Vite dev middleware or static dist/)
    │     └─ Initialize plugin loader, job scheduler, tool dispatcher
    │
    ├─ 7. HTTP Server + WebSocket
    │     ├─ createServer(app)
    │     └─ setupLiveEventsWebSocketServer(server)
    │
    ├─ 8. Startup Side Effects
    │     ├─ reconcilePersistedRuntimeServicesOnStartup()
    │     ├─ Heartbeat scheduler setInterval (if enabled)
    │     │     ├─ tickTimers() — check agent schedules
    │     │     ├─ tickScheduledTriggers() — routine crons
    │     │     ├─ reapOrphanedRuns() — stuck run cleanup
    │     │     └─ resumeQueuedRuns() — restart queued work
    │     └─ DB backup interval (if enabled)
    │
    ├─ 9. waitForExternalAdapters()
    │     Block until all external adapter plugins finish loading
    │
    └─ 10. server.listen(port)
           Server is ready to accept connections
```

### Express App Composition (`app.ts`)

```
Express App
    │
    ├─ express.json({ limit: "10mb" })     ─── Body parsing + raw body for webhooks
    │
    ├─ httpLogger (pino-http)               ─── Request logging
    │
    ├─ privateHostnameGuard                 ─── Block unknown hosts (authenticated/private)
    │
    ├─ actorMiddleware                      ─── Identify caller: board | agent | system
    │
    ├─ /api/auth/* → Better Auth handler   ─── OAuth/session management
    │
    ├─ /llms/* → llmRoutes                 ─── Agent configuration docs endpoint
    │
    ├─ /api (Router)
    │   ├─ boardMutationGuard              ─── CSRF-style origin check for browser sessions
    │   │
    │   ├─ /health              → health.ts
    │   ├─ /companies/*         → companies.ts
    │   ├─ /agents/*            → agents.ts
    │   ├─ /issues/*            → issues.ts
    │   ├─ /projects/*          → projects.ts
    │   ├─ /goals/*             → goals.ts
    │   ├─ /approvals/*         → approvals.ts
    │   ├─ /costs/*             → costs.ts
    │   ├─ /routines/*          → routines.ts
    │   ├─ /secrets/*           → secrets.ts
    │   ├─ /activity/*          → activity.ts
    │   ├─ /dashboard/*         → dashboard.ts
    │   ├─ /sidebar-badges/*    → sidebar-badges.ts
    │   ├─ /instance/*          → instance-settings.ts
    │   ├─ /plugins/*           → plugins.ts
    │   ├─ /adapters/*          → adapters.ts
    │   ├─ /access/*            → access.ts
    │   └─ 404 handler
    │
    ├─ /_plugins/:id/ui/*       → Plugin static UI assets
    │
    ├─ UI Static / Vite Dev     → Serve React app
    │
    └─ errorHandler             ─── Centralized error → HTTP response
```

---

## 5. Request Lifecycle

### Board (Human) Request Flow

```
Browser ──────► Express Server
                    │
                    ├─ 1. JSON body parsing
                    │
                    ├─ 2. httpLogger (request ID assigned)
                    │
                    ├─ 3. privateHostnameGuard
                    │     └─ Authenticated + private? Check Host against allow-list
                    │
                    ├─ 4. actorMiddleware
                    │     ├─ Read session cookie → Better Auth session lookup
                    │     ├─ OR read board API key → boardApiKeys table
                    │     └─ Set req.actor = { type: "board", userId, ... }
                    │
                    ├─ 5. boardMutationGuard (non-GET only)
                    │     └─ Verify Origin/Referer matches trusted origins (CSRF)
                    │
                    ├─ 6. Route handler
                    │     ├─ Validate request body (Zod schema)
                    │     ├─ Check company access
                    │     ├─ Call service layer method
                    │     │     ├─ Drizzle query → PostgreSQL
                    │     │     ├─ Write activity log entry
                    │     │     └─ Publish live event (WebSocket)
                    │     └─ Return JSON response
                    │
                    └─ 7. errorHandler (if error thrown)
                          ├─ HttpError → status code + message
                          ├─ ZodError → 400 + validation details
                          └─ Unknown → 500
```

### Agent API Request Flow

```
AI Agent (via API key) ──────► Express Server
                                   │
                                   ├─ 1-3. (same as board)
                                   │
                                   ├─ 4. actorMiddleware
                                   │     ├─ Read Authorization: Bearer <key>
                                   │     ├─ Hash key → lookup in agentApiKeys table
                                   │     ├─ Verify key not revoked
                                   │     ├─ Load agent + company_id
                                   │     └─ Set req.actor = { type: "agent", agentId, companyId }
                                   │
                                   ├─ 5. (boardMutationGuard skipped for agent keys)
                                   │
                                   ├─ 6. Route handler
                                   │     ├─ Agent scope enforced:
                                   │     │     ├─ Can read own company's tasks/agents/goals
                                   │     │     ├─ Can update own assigned tasks
                                   │     │     ├─ Can create tasks (delegation)
                                   │     │     ├─ Can report cost events
                                   │     │     ├─ Cannot modify budgets or auth
                                   │     │     └─ Cannot bypass approval gates
                                   │     └─ Service call → DB → response
                                   │
                                   └─ 7. Error handling (same)
```

---

## 6. Database Architecture

### Connection Modes

```
┌──────────────────────────────────────────────────────────────────┐
│                     Database Resolution                          │
│                                                                  │
│   ┌─ DATABASE_URL env set? ────────────── YES ─► External PG    │
│   │                                              (Docker, Supa-  │
│   │                                               base, etc.)    │
│   │                                                              │
│   └─ DATABASE_URL not set? ───────────── YES ─► Embedded PG     │
│         │                                        auto-start at   │
│         │                                        free port       │
│         │                                                        │
│         ▼                                                        │
│   ~/.paperclip/instances/<id>/db/                                │
│   (PG data directory, auto-created)                              │
│                                                                  │
│   Connection string:                                             │
│   postgres://paperclip:paperclip@127.0.0.1:<port>/paperclip      │
└──────────────────────────────────────────────────────────────────┘
```

### ORM and Query Layer

```
Route Handler
    │
    ▼
Service Function(db)
    │
    ▼
Drizzle ORM (drizzle-orm/postgres-js)
    │
    ├─ db.select().from(issues).where(...)
    ├─ db.insert(issues).values({...})
    ├─ db.update(issues).set({...}).where(...)
    ├─ db.delete(issues).where(...)
    └─ db.transaction(async (tx) => { ... })
              │
              ▼
         postgres.js driver
              │
              ▼
         PostgreSQL
```

### Entity-Relationship Overview

```
                        ┌──────────────┐
                        │   companies   │
                        │              │
                        │  id (PK)     │
                        │  name        │
                        │  status      │
                        │  budget      │
                        └──────┬───────┘
                               │
              ┌────────────────┼────────────────────────────────┐
              │                │                │               │
              ▼                ▼                ▼               ▼
     ┌──────────────┐  ┌─────────────┐  ┌────────────┐  ┌──────────┐
     │    agents     │  │   projects   │  │   goals    │  │  secrets │
     │              │  │             │  │            │  │          │
     │  company_id  │  │ company_id  │  │ company_id │  │company_id│
     │  reports_to ─┼──┤ lead_agent  │  │ parent_id  │  │  name    │
     │  adapter_type│  │ goal_id ────┼──┤ owner_agent│  │ versions │
     │  budget      │  │ workspaces  │  │            │  └──────────┘
     └──────┬───────┘  └──────┬──────┘  └────────────┘
            │                 │
            │    ┌────────────┘
            │    │
            ▼    ▼
     ┌──────────────────┐         ┌─────────────────┐
     │     issues        │         │   approvals      │
     │                  │         │                 │
     │  company_id      │         │  company_id     │
     │  project_id ─────┤         │  type           │
     │  goal_id         │         │  status         │
     │  parent_id ──────┤         │  payload (JSONB)│
     │  assignee_agent  │         └─────────────────┘
     │  status          │
     │  priority        │         ┌─────────────────┐
     │  documents       │         │  activity_log    │
     └────────┬─────────┘         │                 │
              │                   │  company_id     │
    ┌─────────┼──────────┐        │  actor_type     │
    │         │          │        │  action         │
    ▼         ▼          ▼        │  entity_type    │
┌────────┐ ┌────────┐ ┌──────┐   └─────────────────┘
│comments│ │ attach-│ │docs  │
│        │ │ ments  │ │      │   ┌─────────────────┐
└────────┘ └────────┘ └──────┘   │  cost_events     │
                                 │                 │
         ┌──────────────────┐    │  company_id     │
         │ heartbeat_runs   │    │  agent_id       │
         │                 │    │  provider       │
         │  company_id     │    │  model          │
         │  agent_id       │    │  tokens (I/O)   │
         │  status         │    │  cost_cents     │
         │  invocation_src │    └─────────────────┘
         │  events (child) │
         └─────────────────┘    ┌─────────────────┐
                                │   routines       │
         ┌──────────────────┐   │                 │
         │  budget_policies  │   │  company_id     │
         │                 │   │  agent_id       │
         │  company_id     │   │  triggers       │
         │  entity_type    │   │  variables      │
         │  threshold/limit│   └─────────────────┘
         │  incidents      │
         └─────────────────┘    ┌─────────────────┐
                                │    plugins       │
                                │                 │
                                │  manifest (JSON)│
                                │  config         │
                                │  state / jobs   │
                                │  entities / logs│
                                └─────────────────┘
```

### Company Scoping Invariant

Every business entity has a `company_id` foreign key. All queries are scoped:

```
┌─────────────────────────────────────────────────────┐
│                  Company Boundary                    │
│                                                     │
│  All queries include:                               │
│    WHERE company_id = :companyId                    │
│                                                     │
│  Cross-company access = FORBIDDEN                   │
│  Agent from Company A cannot see Company B data     │
│  Board sees all companies in the deployment         │
└─────────────────────────────────────────────────────┘
```

### Migration System

```
packages/db/src/schema/*.ts  (Drizzle table definitions)
         │
         │  pnpm db:generate
         │  (compiles TS → JS, then drizzle-kit generate)
         ▼
packages/db/src/migrations/NNNN_name.sql
         │
         │  On server startup (or pnpm db:migrate)
         ▼
PostgreSQL (DDL applied via transactional runner)
         │
         │  History tracked in:
         ▼
drizzle.__drizzle_migrations
```

---

## 7. The Heartbeat Engine — Agent Execution Pipeline

The heartbeat engine is the core of Paperclip — it's how agents actually do work. Located in `server/src/services/heartbeat.ts`.

### Full Heartbeat Execution Flow

```
                    ┌─────────────────────────────┐
                    │        TRIGGER SOURCE        │
                    │                             │
                    │  ┌─ Timer (scheduler tick)   │
                    │  ├─ Manual (UI "Invoke")    │
                    │  ├─ Wakeup (task assigned)  │
                    │  └─ Callback (HTTP adapter) │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │  1. PRE-FLIGHT CHECKS        │
                    │                              │
                    │  ├─ Agent paused/terminated?  │
                    │  │     → Skip                 │
                    │  ├─ Run already active?       │
                    │  │     → Queue or skip        │
                    │  ├─ Budget hard limit hit?    │
                    │  │     → Skip + log           │
                    │  └─ Adapter type known?       │
                    │        → Fallback to process  │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │  2. CREATE RUN RECORD         │
                    │                              │
                    │  INSERT INTO heartbeat_runs   │
                    │  status = 'queued'            │
                    │  invocation_source = trigger  │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │  3. CONTEXT ASSEMBLY          │
                    │                              │
                    │  ├─ Load agent config         │
                    │  ├─ Resolve secrets (decrypt) │
                    │  ├─ Merge env vars:           │
                    │  │   agent env                │
                    │  │   + project env            │
                    │  │   + Paperclip runtime env  │
                    │  │     (API_URL, AGENT_ID,    │
                    │  │      RUN_ID, AUTH_TOKEN)    │
                    │  ├─ Resolve workspace          │
                    │  │   (git worktree or default) │
                    │  ├─ Start runtime services     │
                    │  │   if configured             │
                    │  ├─ Assemble context payload:  │
                    │  │   ├─ Assigned issues        │
                    │  │   ├─ Goal chain             │
                    │  │   ├─ Budget snapshot        │
                    │  │   ├─ Recent comments        │
                    │  │   ├─ Skills                 │
                    │  │   └─ Session state (resume) │
                    │  └─ Generate agent JWT (opt.)  │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │  4. ADAPTER DISPATCH          │
                    │                              │
                    │  adapter = getServerAdapter(  │
                    │    agent.adapterType          │
                    │  )                            │
                    │                              │
                    │  result = adapter.execute({   │
                    │    runId, agent, config,      │
                    │    context, onLog, onMeta,    │
                    │    onSpawn, authToken         │
                    │  })                           │
                    │                              │
                    │  ┌─────────────────────────┐ │
                    │  │  Process Adapter:        │ │
                    │  │  spawn child process     │ │
                    │  │  stream stdout/stderr    │ │
                    │  │  monitor exit code       │ │
                    │  │  enforce timeout         │ │
                    │  │  SIGTERM → SIGKILL       │ │
                    │  └─────────────────────────┘ │
                    │                              │
                    │  ┌─────────────────────────┐ │
                    │  │  HTTP Adapter:           │ │
                    │  │  POST to configured URL  │ │
                    │  │  2xx = accepted          │ │
                    │  │  non-2xx = failed        │ │
                    │  │  await callback (async)  │ │
                    │  └─────────────────────────┘ │
                    └──────────────┬──────────────┘
                                   │
                                   │  (Agent runs, does work,
                                   │   calls Paperclip API to
                                   │   update tasks, post
                                   │   comments, report costs)
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │  5. RUN COMPLETION            │
                    │                              │
                    │  ├─ Update heartbeat_runs     │
                    │  │   status → succeeded/failed│
                    │  │   finished_at = now()      │
                    │  │   Store transcript ref     │
                    │  │   Store usage stats        │
                    │  │                            │
                    │  ├─ Update agent status       │
                    │  │   running → idle / error   │
                    │  │                            │
                    │  ├─ Session persistence       │
                    │  │   Store session params for │
                    │  │   next run resume          │
                    │  │                            │
                    │  ├─ Cost processing           │
                    │  │   Infer cost from adapter  │
                    │  │   Insert cost_events       │
                    │  │   Check budget thresholds  │
                    │  │                            │
                    │  ├─ Log activity              │
                    │  │                            │
                    │  └─ Publish live event (WS)   │
                    └──────────────────────────────┘
```

### Context Delivery Modes

```
┌─────────────────────────┐    ┌─────────────────────────────────┐
│     THIN CONTEXT        │    │        FAT CONTEXT              │
│                         │    │                                 │
│  Only IDs + pointers:   │    │  Full payloads included:        │
│  - agentId              │    │  - agentId + full agent record  │
│  - companyId            │    │  - All assigned issues (full)   │
│  - issueIds[]           │    │  - Goal summary text            │
│  - API URL              │    │  - Budget snapshot (spent/limit)│
│  - Auth token           │    │  - Recent comments on issues    │
│                         │    │  - Skills content               │
│  Agent fetches details  │    │  - Session resume data          │
│  via Paperclip API      │    │                                 │
└─────────────────────────┘    └─────────────────────────────────┘
```

---

## 8. Adapter System Architecture

### Adapter Registry

```
┌────────────────────────────────────────────────────────────────┐
│                     ADAPTER REGISTRY                            │
│                  (server/src/adapters/registry.ts)              │
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   BUILT-IN ADAPTERS                      │   │
│  │                                                         │   │
│  │  "process"           ← Generic shell command            │   │
│  │  "http"              ← Generic HTTP webhook             │   │
│  │  "claude_local"      ← @paperclipai/adapter-claude-local│   │
│  │  "codex_local"       ← @paperclipai/adapter-codex-local │   │
│  │  "cursor"            ← @paperclipai/adapter-cursor-local│   │
│  │  "gemini_local"      ← @paperclipai/adapter-gemini-local│   │
│  │  "opencode_local"    ← @paperclipai/adapter-opencode    │   │
│  │  "pi_local"          ← @paperclipai/adapter-pi-local    │   │
│  │  "openclaw_gateway"  ← @paperclipai/adapter-openclaw-gw │   │
│  │  "hermes_local"      ← hermes-paperclip-adapter (npm)   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  EXTERNAL ADAPTERS                       │   │
│  │              (loaded via plugin-loader.ts)               │   │
│  │                                                         │   │
│  │  Loaded from ~/.paperclip/adapter-plugins.json          │   │
│  │  or via UI Adapter Manager                              │   │
│  │                                                         │   │
│  │  Each must export createServerAdapter() returning:      │   │
│  │  { type, execute, testEnvironment?, models?, ... }      │   │
│  │                                                         │   │
│  │  Can override built-in types (with fallback restore)    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                │
│  Resolution: getServerAdapter(type)                            │
│    1. Check active registry Map                                │
│    2. Found? Return adapter module                             │
│    3. Not found? Return generic "process" adapter              │
│                                                                │
│  Startup: waitForExternalAdapters()                            │
│    Block server.listen() until all external adapters loaded    │
└────────────────────────────────────────────────────────────────┘
```

### Adapter Package Internal Structure

```
packages/adapters/claude-local/
├── src/
│   ├── index.ts                 # Metadata: type, label, models[]
│   ├── server/
│   │   ├── index.ts             # Re-exports: execute, test, sessionCodec
│   │   ├── execute.ts           # Spawns 'claude' CLI, streams output
│   │   ├── test.ts              # testEnvironment: check CLI installed
│   │   ├── parse.ts             # Parse Claude JSON output
│   │   ├── skills.ts            # Skill sync to CLAUDE.md
│   │   ├── models.ts            # Model listing / detection
│   │   └── quota.ts             # Provider quota checking
│   ├── ui/
│   │   ├── index.ts             # UI exports
│   │   ├── parse-stdout.ts      # Transcript rendering for board UI
│   │   └── build-config.ts      # Config form builder
│   └── cli/
│       └── format.ts            # CLI output formatting
└── package.json
```

### ServerAdapterModule Interface

```typescript
interface ServerAdapterModule {
  type: string;                                    // "claude_local"
  label?: string;                                  // "Claude Code (local)"
  models?: { id: string; label: string }[];

  execute(ctx: AdapterExecutionContext):            // REQUIRED
    Promise<AdapterExecutionResult>;

  testEnvironment?(ctx): Promise<TestResult>;      // Optional
  sessionCodec?: AdapterSessionCodec;              // Optional
  listModels?(): Promise<Model[]>;                 // Optional
  detectModel?(config): Promise<string>;           // Optional
  getConfigSchema?(): AdapterConfigSchema;         // Optional
  onHireApproved?(agent): Promise<void>;           // Optional
  supportsLocalAgentJwt?: boolean;                 // Optional
  getQuotaWindows?(config): Promise<QuotaWindow>;  // Optional
}
```

---

## 9. Authentication and Authorization

### Dual Auth Model

```
┌─────────────────────────────────────────────────────────────┐
│                    ACTOR MIDDLEWARE                           │
│               (middleware/auth.ts)                            │
│                                                             │
│  Incoming Request                                           │
│       │                                                     │
│       ├─── Mode: local_trusted?                             │
│       │         └─ YES → req.actor = { type: "board",       │
│       │                    userId: synthetic_board_user }    │
│       │                                                     │
│       ├─── Session cookie present?                          │
│       │         └─ Better Auth session lookup               │
│       │           └─ Valid → req.actor = { type: "board",   │
│       │                       userId, memberships }         │
│       │                                                     │
│       ├─── Authorization: Bearer <key>?                     │
│       │    ├─── Hash key, check board_api_keys?             │
│       │    │         └─ Match → req.actor = { type: "board" │
│       │    │                     + userId from key }        │
│       │    │                                                │
│       │    └─── Hash key, check agent_api_keys?             │
│       │              └─ Match → req.actor = { type: "agent",│
│       │                          agentId, companyId }       │
│       │                                                     │
│       └─── JWT token? (for agent self-auth during runs)     │
│                 └─ verifyLocalAgentJwt                      │
│                   └─ Valid → req.actor = { type: "agent",   │
│                               agentId, companyId, runId }   │
└─────────────────────────────────────────────────────────────┘
```

### Permission Matrix

```
┌──────────────────────────┬───────┬────────┐
│         Action           │ Board │ Agent  │
├──────────────────────────┼───────┼────────┤
│ Create company           │  YES  │   NO   │
│ Create agent (direct)    │  YES  │   NO   │
│ Request agent hire       │  YES  │  YES   │
│ Approve hire/strategy    │  YES  │   NO   │
│ Pause/resume agent       │  YES  │   NO   │
│ Terminate agent          │  YES  │   NO   │
│ Create/update task       │  YES  │  YES   │
│ Force reassign task      │  YES  │ Limited│
│ Report cost event        │  YES  │  YES   │
│ Set company budget       │  YES  │   NO   │
│ Set subordinate budget   │  YES  │  YES*  │
│ Read own company data    │  ALL  │  YES   │
│ Read other company data  │  ALL  │   NO   │
│ Modify auth/keys         │  YES  │   NO   │
├──────────────────────────┴───────┴────────┤
│ * Manager agents can set budgets for      │
│   their direct reports only               │
└───────────────────────────────────────────┘
```

### API Key Security

```
Agent Key Creation:
  1. Generate random key
  2. Show plaintext to board user (ONE TIME ONLY)
  3. Hash the key (bcrypt/sha256)
  4. Store ONLY the hash in agent_api_keys table

Agent Key Usage:
  1. Agent sends Authorization: Bearer <plaintext_key>
  2. Server hashes the key
  3. Looks up hash in agent_api_keys
  4. If match → authenticated as that agent
  5. Updates last_used_at timestamp
```

---

## 10. Task Lifecycle and State Machine

### Issue Status Transitions

```
                 ┌─────────────────────────────────────────┐
                 │                                         │
                 ▼                                         │
            ┌─────────┐                                    │
            │ backlog  │                                    │
            └────┬─────┘                                    │
                 │                                         │
                 ▼                                         │
            ┌─────────┐        ┌─────────┐                 │
            │  todo    │───────►│ blocked │─────────────────┘
            └────┬─────┘        └────┬────┘        (→ todo or
                 │                   │              → in_progress)
                 ▼                   │
          ┌──────────────┐           │
          │ in_progress  │◄──────────┘
          │              │
          │ (atomic      │
          │  checkout    │
          │  required)   │
          └──────┬───────┘
                 │
                 ├──────────────────┐
                 ▼                  ▼
          ┌──────────────┐   ┌───────────┐
          │  in_review   │   │   done    │  ◄─── TERMINAL
          └──────┬───────┘   └───────────┘
                 │
                 ├─── (back to in_progress)
                 │
                 ▼
          ┌───────────┐
          │   done    │  ◄─── TERMINAL
          └───────────┘

          ┌───────────┐
          │ cancelled  │  ◄─── TERMINAL (from any non-terminal state)
          └───────────┘


  Side Effects:
  ┌──────────────────────────────────────────────────┐
  │ → in_progress : sets started_at (if null)        │
  │ → done        : sets completed_at                │
  │ → cancelled   : sets cancelled_at                │
  └──────────────────────────────────────────────────┘
```

### Atomic Checkout Protocol

```
Agent A                    Server                     PostgreSQL
  │                          │                            │
  │  POST /issues/:id/       │                            │
  │  checkout                │                            │
  │  { agentId: A,           │                            │
  │    expectedStatuses:     │                            │
  │    ["todo","backlog"] }  │                            │
  │ ─────────────────────►   │                            │
  │                          │  UPDATE issues             │
  │                          │  SET assignee = A,         │
  │                          │      status = 'in_progress'│
  │                          │  WHERE id = :id            │
  │                          │    AND status IN (?)       │
  │                          │    AND (assignee IS NULL    │
  │                          │      OR assignee = A)      │
  │                          │ ──────────────────────►    │
  │                          │                            │
  │                          │  rows_affected = 1         │
  │                          │ ◄──────────────────────    │
  │                          │                            │
  │  200 OK                  │                            │
  │ ◄─────────────────────   │                            │
  │                          │                            │
                                                          
Agent B (concurrent)         │                            │
  │  POST /issues/:id/       │                            │
  │  checkout                │                            │
  │  { agentId: B }          │                            │
  │ ─────────────────────►   │                            │
  │                          │  UPDATE issues ...         │
  │                          │ ──────────────────────►    │
  │                          │                            │
  │                          │  rows_affected = 0         │
  │                          │  (already checked out!)    │
  │                          │ ◄──────────────────────    │
  │                          │                            │
  │  409 Conflict            │                            │
  │  { owner: A,             │                            │
  │    status: in_progress } │                            │
  │ ◄─────────────────────   │                            │
```

---

## 11. Agent State Machine

```
                    ┌──────────────┐
                    │    active     │ (initial — heartbeat enabled)
                    │              │
                    └──────┬───────┘
                           │
                     ┌─────┴─────┐
                     ▼           ▼
              ┌──────────┐ ┌──────────┐
              │   idle    │ │  paused  │
              │          │ │         │
              │(no active│ │(by board │
              │ run)     │ │ or budget│
              └────┬─────┘ │ hard     │
                   │       │ stop)    │
                   ▼       └────┬────┘
              ┌──────────┐      │
              │  running  │      │
              │          │◄─────┘ (resume → idle → running)
              │(heartbeat│
              │ active)  │
              └────┬─────┘
                   │
              ┌────┴─────┐
              ▼          ▼
         ┌────────┐ ┌────────┐
         │  idle   │ │ error  │
         │        │ │       │
         └────────┘ └───┬────┘
                        │
                        ▼
                   ┌────────┐
                   │  idle   │  (error recovery)
                   └────────┘

         ┌──────────────────────────┐
         │      terminated          │  ◄─── From ANY state
         │                         │       Board only
         │   (IRREVERSIBLE)        │       Cannot be resumed
         └──────────────────────────┘

  Transitions:
    idle     → running       (heartbeat starts)
    running  → idle          (heartbeat completes successfully)
    running  → error         (heartbeat fails)
    error    → idle          (recovery/acknowledged)
    idle     → paused        (board pause or budget hard stop)
    running  → paused        (cancel active run first, then pause)
    paused   → idle          (board resume)
    *        → terminated    (board only, irreversible)
```

---

## 12. Cost and Budget Enforcement Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│                    COST EVENT INGESTION                          │
│                                                                 │
│  Agent reports cost:                                            │
│  POST /companies/:id/cost-events                                │
│  {                                                              │
│    agentId, issueId, provider,                                  │
│    model, inputTokens, outputTokens,                            │
│    costCents, occurredAt                                        │
│  }                                                              │
│                                                                 │
│  OR: Adapter auto-infers cost from run usage stats              │
│       (via billing.ts inferOpenAiCompatibleBiller)              │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     BUDGET CHECK                                │
│                                                                 │
│  For each cost event:                                           │
│                                                                 │
│    1. Aggregate agent's monthly spend                           │
│       spent_monthly_cents += costCents                          │
│                                                                 │
│    2. Check budget_policies for this agent:                     │
│                                                                 │
│       ┌──────────────────────────────────────────────┐          │
│       │                                              │          │
│       │  spent < 80% of limit                        │          │
│       │    → Continue normally                       │          │
│       │                                              │          │
│       │  spent ≥ 80% of limit (soft alert)           │          │
│       │    → Emit warning activity event             │          │
│       │    → Show in dashboard                       │          │
│       │                                              │          │
│       │  spent ≥ 100% of limit (HARD STOP)           │          │
│       │    → Set agent status = 'paused'             │          │
│       │    → Block new heartbeat invocations         │          │
│       │    → Create budget_incident record           │          │
│       │    → Emit high-priority activity event       │          │
│       │    → Publish live event (WebSocket to UI)    │          │
│       │                                              │          │
│       └──────────────────────────────────────────────┘          │
│                                                                 │
│  Board Override:                                                │
│    - Raise budget → agent resumes                               │
│    - Or manually resume agent                                   │
└─────────────────────────────────────────────────────────────────┘
```

### Budget Hierarchy

```
┌──────────────────────────────────────────────┐
│            Company Monthly Budget            │
│         (set by board, top-level cap)        │
│                                              │
│    ┌──────────────────────────────────────┐   │
│    │     Agent A Budget: $100/month       │   │
│    │     Spent: $73.42                    │   │
│    │     ████████████████████░░░░░ 73%    │   │
│    └──────────────────────────────────────┘   │
│                                              │
│    ┌──────────────────────────────────────┐   │
│    │     Agent B Budget: $50/month        │   │
│    │     Spent: $49.80                    │   │
│    │     █████████████████████████████ 99% │   │
│    │     ⚠️  APPROACHING HARD STOP        │   │
│    └──────────────────────────────────────┘   │
│                                              │
│    ┌──────────────────────────────────────┐   │
│    │     Agent C Budget: $200/month       │   │
│    │     Spent: $200.00                   │   │
│    │     ██████████████████████████████100%│   │
│    │     🛑 PAUSED — HARD STOP            │   │
│    └──────────────────────────────────────┘   │
│                                              │
│    Optional: Project Budget Caps             │
└──────────────────────────────────────────────┘
```

---

## 13. Real-Time Event System

```
┌─────────────────────────────────────────────────────────────┐
│                   LIVE EVENT FLOW                            │
│                                                             │
│  Service Layer (any mutation)                               │
│       │                                                     │
│       │  publishLiveEvent({                                 │
│       │    companyId, type, payload                         │
│       │  })                                                 │
│       │                                                     │
│       ▼                                                     │
│  Live Events Service                                        │
│  (server/src/services/live-events.ts)                       │
│       │                                                     │
│       │  In-memory EventEmitter                             │
│       │  per company subscription                           │
│       │                                                     │
│       ▼                                                     │
│  WebSocket Server                                           │
│  (server/src/realtime/live-events-ws.ts)                    │
│       │                                                     │
│       │  Path: /api/companies/:companyId/events/ws          │
│       │  One connection per browser tab per company         │
│       │                                                     │
│       ▼                                                     │
│  Browser (React UI)                                         │
│  (ui/src/context/LiveUpdatesProvider.tsx)                    │
│       │                                                     │
│       ├─ Invalidate React Query cache                       │
│       │   (auto-refresh affected data)                      │
│       │                                                     │
│       ├─ Show toast notifications                           │
│       │                                                     │
│       └─ Update in-memory UI state                          │
│                                                             │
│  Event Types:                                               │
│  ┌────────────────────────────────────────────────┐         │
│  │ agent.status_changed    issue.updated           │         │
│  │ agent.run.started       issue.comment.created   │         │
│  │ agent.run.completed     approval.created        │         │
│  │ agent.run.failed        approval.decided        │         │
│  │ agent.run.log           budget.threshold         │         │
│  │ agent.run.cancelled     cost.event.created      │         │
│  │ ... and more                                    │         │
│  └────────────────────────────────────────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

---

## 14. UI Architecture

### Component Tree

```
<StrictMode>
  <QueryClientProvider>           ── TanStack React Query (server state cache)
    <ThemeProvider>                ── Light/dark theme
      <BrowserRouter>             ── React Router (company-prefix-aware)
        <CompanyProvider>         ── Selected company context
          <EditorAutocompleteProvider>
            <ToastProvider>
              <LiveUpdatesProvider>  ── WebSocket connection per company
                <TooltipProvider>
                  <BreadcrumbProvider>
                    <SidebarProvider>
                      <PanelProvider>
                        <PluginLauncherProvider>
                          <DialogProvider>
                            <App />   ── Route definitions
```

### Routing Architecture

```
App.tsx Routes
    │
    ├─ /auth                     → Login page (authenticated mode)
    ├─ /board-claim/:token       → Board claim flow
    ├─ /cli-auth/:id             → CLI device auth flow
    ├─ /invite/:token            → Invite landing page
    │
    ├─ /instance/settings/*      → Instance-wide settings
    │   ├─ /general
    │   ├─ /heartbeats
    │   ├─ /experimental
    │   ├─ /plugins
    │   └─ /adapters
    │
    ├─ /                         → CompanyRootRedirect
    │                               → /<issuePrefix>/dashboard
    │
    └─ /:companyPrefix/*         → Layout (shell)
        │
        ├─ CompanyRail           (left: company icons)
        ├─ Sidebar               (left: nav links)
        ├─ BreadcrumbBar         (top: breadcrumbs)
        └─ Main Content (Outlet)
            │
            ├─ /dashboard        → Dashboard page
            ├─ /onboarding       → Onboarding wizard
            ├─ /companies        → Company management
            ├─ /company/settings → Company settings
            ├─ /org              → Org chart (SVG tree)
            ├─ /agents           → Agent list
            ├─ /agents/:id       → Agent detail + runs
            ├─ /projects         → Project list
            ├─ /projects/:id     → Project detail + tabs
            ├─ /issues           → Issue list/board
            ├─ /issues/:id       → Issue detail
            ├─ /routines         → Routine list
            ├─ /routines/:id     → Routine detail
            ├─ /goals            → Goal tree
            ├─ /goals/:id        → Goal detail
            ├─ /approvals        → Approval queue
            ├─ /costs            → Cost dashboard
            ├─ /activity         → Activity feed
            ├─ /inbox            → Agent inbox
            └─ /plugins/:id      → Plugin pages
```

### State Management Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                      UI STATE LAYERS                             │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ Layer 1: SERVER STATE (TanStack React Query)               │  │
│  │                                                            │  │
│  │  useQuery(['companies', companyId, 'agents'], fetchFn)     │  │
│  │  useQuery(['issues', companyId, filters], fetchFn)         │  │
│  │  useMutation(updateIssueFn, { onSuccess: invalidate })     │  │
│  │                                                            │  │
│  │  Auto-refetch on:                                          │  │
│  │    - Window focus (staleTime: 30s)                         │  │
│  │    - Live WebSocket events (invalidation)                  │  │
│  │    - Mutation success                                      │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ Layer 2: GLOBAL UI STATE (React Context)                   │  │
│  │                                                            │  │
│  │  CompanyContext    — selected company, company list         │  │
│  │  ThemeContext      — light/dark mode                       │  │
│  │  SidebarContext    — open/closed, width                    │  │
│  │  PanelContext      — properties panel state                │  │
│  │  DialogContext     — modal dialogs                         │  │
│  │  ToastContext      — notification queue                    │  │
│  │  BreadcrumbContext — current breadcrumb trail              │  │
│  │  LiveUpdatesCtx   — WebSocket connection + events          │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │ Layer 3: LOCAL PERSISTENCE (localStorage)                  │  │
│  │                                                            │  │
│  │  paperclip.selectedCompanyId                               │  │
│  │  paperclip.companyRailOrder                                │  │
│  │  paperclip:issues-view (list/board mode, filters)          │  │
│  │  paperclip.inboxTab                                        │  │
│  │  ... and more per-feature keys                             │  │
│  └────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### Company-Aware URL Scheme

```
URL Structure:
  /<issuePrefix>/<page>/<id>

Examples:
  /PAP/dashboard          → Paperclip company dashboard
  /PAP/issues/PAP-42      → Issue #42 in Paperclip company
  /MKT/agents/abc-123     → Agent abc-123 in Marketing company

Company Selector:
  1. CompanyProvider loads companies from API
  2. Matches URL prefix to company.issuePrefix
  3. If mismatch → redirect to canonical prefix casing
  4. Stores selectedCompanyId in localStorage
  5. All Link/NavLink/Navigate components auto-prepend prefix
```

---

## 15. Plugin System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PLUGIN ARCHITECTURE                           │
│                                                                     │
│  ┌────────────────────┐        ┌─────────────────────────────────┐  │
│  │   Plugin Package    │        │        SERVER (HOST)            │  │
│  │                    │        │                                 │  │
│  │  manifest.json     │◄──────►│  Plugin Loader                  │  │
│  │  worker.js         │        │    ├─ Load manifest             │  │
│  │  (optional ui/)    │        │    ├─ Validate capabilities     │  │
│  │                    │        │    └─ Start worker process      │  │
│  └────────────────────┘        │                                 │  │
│                                │  Plugin Worker Manager          │  │
│  ┌────────────────────┐        │    ├─ Spawn Node.js subprocess  │  │
│  │   Worker Process    │◄─JSON-RPC─►│    ├─ JSON-RPC bridge       │  │
│  │                    │        │    └─ Capability-gated API      │  │
│  │  Uses Plugin SDK:  │        │                                 │  │
│  │  - definePlugin()  │        │  Plugin Services:               │  │
│  │  - ctx.events      │        │    ├─ plugin-job-scheduler      │  │
│  │  - ctx.tools       │        │    ├─ plugin-job-coordinator    │  │
│  │  - ctx.state       │        │    ├─ plugin-event-bus          │  │
│  │  - ctx.http        │        │    ├─ plugin-tool-dispatcher    │  │
│  │  - ctx.issues      │        │    ├─ plugin-state-store        │  │
│  │  - ctx.agents      │        │    ├─ plugin-secrets-handler    │  │
│  │  - ctx.jobs        │        │    └─ plugin-lifecycle          │  │
│  └────────────────────┘        │                                 │  │
│                                │  Plugin Routes (/api/plugins/*) │  │
│                                │    ├─ CRUD + enable/disable     │  │
│                                │    ├─ Tool execution            │  │
│                                │    ├─ Webhook delivery          │  │
│                                │    ├─ Job trigger/status        │  │
│                                │    └─ Config/state management   │  │
│                                └─────────────────────────────────┘  │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                    UI INTEGRATION                            │    │
│  │                                                             │    │
│  │  PluginSlotOutlet  — Renders plugin widgets in:             │    │
│  │    ├─ Dashboard widget slot                                 │    │
│  │    ├─ Sidebar slot                                          │    │
│  │    └─ Custom page routes                                    │    │
│  │                                                             │    │
│  │  Plugin Bridge (bridge.ts) — iframe communication           │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                     │
│  Plugin Capabilities (fine-grained permissions):                    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │ read:issues, write:issues, read:agents, write:agents,       │    │
│  │ read:projects, write:projects, read:config, write:config,   │    │
│  │ read:state, write:state, read:entities, write:entities,     │    │
│  │ events:subscribe, events:publish, tools:register,           │    │
│  │ jobs:schedule, http:request, secrets:read, telemetry:write  │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 16. Company Portability System

```
┌─────────────────────────────────────────────────────────────────┐
│                     EXPORT PIPELINE                              │
│                                                                 │
│  Company in DB                                                  │
│       │                                                         │
│       ▼                                                         │
│  companyPortabilityService.export(companyId, options)            │
│       │                                                         │
│       ├─ Serialize company metadata                             │
│       ├─ Serialize agents (strip env-specific paths)            │
│       ├─ Serialize teams / org structure                        │
│       ├─ Serialize projects + optional tasks                    │
│       ├─ Serialize skills                                       │
│       ├─ Convert routines → recurring TASK.md                   │
│       ├─ Strip secret values → portable declarations            │
│       ├─ Preserve workspace policy metadata                     │
│       └─ Generate:                                              │
│            ├─ COMPANY.md (vendor-neutral markdown)               │
│            ├─ .paperclip.yaml (Paperclip-specific fidelity)     │
│            ├─ agents/*/AGENTS.md                                │
│            ├─ teams/*/TEAM.md                                   │
│            ├─ projects/*/PROJECT.md                              │
│            ├─ tasks/*/TASK.md                                   │
│            └─ skills/*/SKILL.md                                 │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     IMPORT PIPELINE                              │
│                                                                 │
│  Package (directory or archive)                                 │
│       │                                                         │
│       ▼                                                         │
│  1. PREVIEW (dry-run)                                           │
│     ├─ Parse COMPANY.md + .paperclip.yaml                       │
│     ├─ Discover agents, teams, projects, tasks, skills          │
│     ├─ Detect collisions with existing entities                 │
│     └─ Return preview manifest                                  │
│                                                                 │
│  2. APPLY                                                       │
│     ├─ Target: new company or existing company                  │
│     ├─ Collision strategy: rename | skip | replace              │
│     ├─ Create/update entities in DB                             │
│     ├─ Remap workspace keys to local workspace IDs             │
│     ├─ Convert recurring TASK.md → Paperclip routines           │
│     ├─ Force-pause all imported heartbeat timers                │
│     │   (nothing starts running unexpectedly)                   │
│     └─ Warn on unpinned GitHub refs                             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 17. Routine and Scheduling System

```
┌─────────────────────────────────────────────────────────────────┐
│                    ROUTINE SYSTEM                                │
│                                                                 │
│  Routine Record                                                 │
│  ├─ id, company_id                                              │
│  ├─ title, description                                          │
│  ├─ agent_id (who executes)                                     │
│  ├─ issue_template (title, body, priority, project)             │
│  └─ variables[] (runtime substitution)                          │
│                                                                 │
│  Routine Triggers                                               │
│  ├─ Schedule: cron expression + timezone                        │
│  │     e.g., "0 9 * * 1-5" → weekdays at 9am ET               │
│  │                                                              │
│  ├─ Webhook: unique public URL                                  │
│  │     POST /routine-triggers/public/:publicId/fire             │
│  │     (can include HMAC secret validation)                     │
│  │                                                              │
│  └─ API: manual trigger via authenticated API call              │
│         POST /routines/:id/run                                  │
│                                                                 │
│  Execution Flow:                                                │
│                                                                 │
│  Trigger fires                                                  │
│       │                                                         │
│       ▼                                                         │
│  routineService.tickScheduledTriggers(now)                      │
│       │                                                         │
│       ├─ Check: is it time? (nextCronTickInTimeZone)            │
│       ├─ Check: idempotency (routine_runs dedup)                │
│       │                                                         │
│       ▼                                                         │
│  Create issue from routine template                             │
│       │                                                         │
│       ├─ Substitute variables (date, time, etc.)                │
│       ├─ Set assignee to routine's agent                        │
│       └─ Set status to 'todo'                                   │
│                                                                 │
│       ▼                                                         │
│  Wakeup agent (if heartbeat policy allows)                      │
│       │                                                         │
│       ▼                                                         │
│  Agent picks up issue via normal heartbeat flow                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 18. Secret Management

```
┌─────────────────────────────────────────────────────────────────┐
│                    SECRET MANAGEMENT                             │
│                                                                 │
│  Agent config env vars:                                         │
│  {                                                              │
│    "OPENAI_API_KEY": "secret://company-secrets/openai-key/v1",  │
│    "PUBLIC_VAR": "some-plain-value"                              │
│  }                                                              │
│                                                                 │
│  Resolution at runtime (heartbeat context assembly):            │
│                                                                 │
│  1. Scan env for secret:// references                           │
│  2. Load company_secrets + company_secret_versions from DB      │
│  3. Decrypt version material using provider:                    │
│                                                                 │
│     ┌──────────────────────────────────────────────┐            │
│     │  Provider: local_encrypted                    │            │
│     │                                              │            │
│     │  Key: ~/.paperclip/instances/default/         │            │
│     │       secrets/master.key                      │            │
│     │                                              │            │
│     │  Override: PAPERCLIP_SECRETS_MASTER_KEY       │            │
│     │  Override: PAPERCLIP_SECRETS_MASTER_KEY_FILE  │            │
│     │                                              │            │
│     │  Algorithm: AES-256-GCM                       │            │
│     └──────────────────────────────────────────────┘            │
│                                                                 │
│  4. Replace secret refs with decrypted values                   │
│  5. Inject into agent process environment                       │
│                                                                 │
│  Safety:                                                        │
│  - API responses redact secret values                           │
│  - Activity logs never persist raw secrets                      │
│  - Export strips all secret values                              │
│  - Strict mode blocks inline sensitive env values               │
│    (keys matching *_API_KEY, *_TOKEN, *_SECRET)                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 19. Deployment Modes

```
┌─────────────────────────────────────────────────────────────────┐
│                    DEPLOYMENT MODES                              │
│                                                                 │
│  ┌─────────────────────────────────┐                            │
│  │     MODE: local_trusted         │                            │
│  │                                 │                            │
│  │  Auth: Implicit (no login)      │                            │
│  │  Exposure: private only         │                            │
│  │  Users: Single operator         │                            │
│  │  DB: Embedded PostgreSQL        │                            │
│  │  Network: localhost:3100        │                            │
│  │  Company deletion: enabled      │                            │
│  │                                 │                            │
│  │  Best for: local development,   │                            │
│  │  solo use, getting started      │                            │
│  └─────────────────────────────────┘                            │
│                                                                 │
│  ┌─────────────────────────────────┐                            │
│  │     MODE: authenticated         │                            │
│  │                                 │                            │
│  │  Auth: Better Auth (OAuth/pwd)  │                            │
│  │  Exposure: private OR public    │                            │
│  │  Users: Multiple (with roles)   │                            │
│  │  DB: Embedded or External PG    │                            │
│  │  Network: configurable host     │                            │
│  │  Company deletion: disabled     │                            │
│  │                                 │                            │
│  │  Private:                       │                            │
│  │    - Hostname allowlist         │                            │
│  │    - Tailscale-friendly         │                            │
│  │    - pnpm dev --tailscale-auth  │                            │
│  │                                 │                            │
│  │  Public:                        │                            │
│  │    - Requires explicit base URL │                            │
│  │    - Full session management    │                            │
│  │    - CSRF protection active     │                            │
│  │                                 │                            │
│  │  Best for: shared access,       │                            │
│  │  remote access, production      │                            │
│  └─────────────────────────────────┘                            │
│                                                                 │
│  Database Modes (orthogonal to deployment mode):                │
│                                                                 │
│  ┌─────────────┐ ┌──────────────┐ ┌──────────────────┐         │
│  │  Embedded   │ │ Docker PG    │ │ Hosted (Supabase) │         │
│  │  PostgreSQL │ │ (port 5432)  │ │ (pooled, port     │         │
│  │  (auto)     │ │              │ │  6543)             │         │
│  │  Zero setup │ │ docker       │ │ DATABASE_URL=      │         │
│  │  No env var │ │ compose up   │ │ postgres://...     │         │
│  └─────────────┘ └──────────────┘ └──────────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 20. Background Processing

### Server-Side Timers and Workers

```
┌─────────────────────────────────────────────────────────────────┐
│              BACKGROUND PROCESSING OVERVIEW                     │
│                                                                 │
│  All background work runs IN-PROCESS (no external queue)        │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Heartbeat Scheduler (setInterval, configurable period) │    │
│  │                                                         │    │
│  │  Every tick:                                            │    │
│  │    1. tickTimers()                                      │    │
│  │       Scan agents with heartbeat enabled                │    │
│  │       If interval elapsed → enqueue wakeup              │    │
│  │                                                         │    │
│  │    2. tickScheduledTriggers()                           │    │
│  │       Scan routine triggers with cron schedules         │    │
│  │       If cron matches → create issue + wakeup agent     │    │
│  │                                                         │    │
│  │    3. reapOrphanedRuns()                                │    │
│  │       Find runs stuck in 'running' > 5 min              │    │
│  │       Mark as failed/timed_out                          │    │
│  │                                                         │    │
│  │    4. resumeQueuedRuns()                                │    │
│  │       Find runs in 'queued' that can now proceed        │    │
│  │       (previous run for same agent completed)           │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Plugin Job Scheduler (~30s ticks)                      │    │
│  │                                                         │    │
│  │  Checks plugin_jobs for due jobs                        │    │
│  │  Dispatches to plugin workers via JSON-RPC              │    │
│  │  Tracks plugin_job_runs state                           │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  DB Backup Timer (default: every 60 min)                │    │
│  │                                                         │    │
│  │  Creates logical backup (pg_dump equivalent)            │    │
│  │  Retains 30 days by default                             │    │
│  │  Stored at ~/.paperclip/instances/default/data/backups/ │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Feedback Export Flush (every 5s)                       │    │
│  │                                                         │    │
│  │  Flushes queued feedback trace exports                  │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  WebSocket Connection Manager                           │    │
│  │                                                         │    │
│  │  Maintains per-company WebSocket connections             │    │
│  │  Broadcasts live events to subscribed browsers          │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
│  Shutdown:                                                      │
│  SIGINT/SIGTERM →                                               │
│    1. Flush telemetry                                           │
│    2. Close WebSocket connections                               │
│    3. Stop embedded PostgreSQL (if used)                        │
│    4. Process exit                                              │
└─────────────────────────────────────────────────────────────────┘
```

### End-to-End Data Flow Summary

```
    Human (Board)                    AI Agent
         │                               │
         │  Create company,              │
         │  define goals,                │
         │  hire agents,                 │
         │  create tasks                 │
         │                               │
         ▼                               │
    ┌─────────┐                          │
    │ React UI│──── HTTP/WS ────► ┌──────────────┐
    │         │                   │ Express API  │
    │         │◄──── WS events ──│              │
    └─────────┘                   │ ┌──────────┐ │
                                  │ │ Services │ │
                                  │ └────┬─────┘ │
                                  │      │       │
                                  │ ┌────┴─────┐ │
                                  │ │ Drizzle  │ │
                                  │ │ (ORM)    │ │
                                  │ └────┬─────┘ │
                                  │      │       │
                                  │ ┌────┴─────┐ │
                                  │ │PostgreSQL│ │
                                  │ └──────────┘ │
                                  │              │
                                  │ Heartbeat    │
                                  │ Engine       │
                                  │    │         │
                                  └────┼─────────┘
                                       │
                             ┌─────────┴─────────┐
                             │  Adapter Registry  │
                             │                   │
                             │  getServerAdapter  │
                             │  (adapterType)     │
                             └─────────┬─────────┘
                                       │
                              ┌────────┴────────┐
                              │ Agent Process / │
                              │ HTTP Endpoint   │──► AI Agent does work
                              └────────┬────────┘
                                       │
                                       │ Agent calls back:
                                       │ - Update tasks
                                       │ - Post comments
                                       │ - Report costs
                                       │
                                       ▼
                              ┌────────────────┐
                              │ Paperclip API  │
                              │ (agent auth)   │
                              └────────────────┘
```

---

*This architecture document reflects the Paperclip V1 codebase. For implementation specifics, see the source code in the referenced files. For product context, see [GOAL.md](./GOAL.md) and [PRODUCT.md](./PRODUCT.md).*
