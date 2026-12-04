# Paperclip — The Complete Beginner's Guide

## Table of Contents

1. [What is Paperclip?](#1-what-is-paperclip)
2. [The Problem Paperclip Solves](#2-the-problem-paperclip-solves)
3. [Core Concepts (The Mental Model)](#3-core-concepts-the-mental-model)
4. [Features Overview](#4-features-overview)
5. [How to Install and Run Paperclip](#5-how-to-install-and-run-paperclip)
6. [Your First 10 Minutes — A Walkthrough](#6-your-first-10-minutes--a-walkthrough)
7. [Understanding the Dashboard](#7-understanding-the-dashboard)
8. [Working with Agents](#8-working-with-agents)
9. [The Task (Issue) System](#9-the-task-issue-system)
10. [Goals and Projects](#10-goals-and-projects)
11. [Cost Control and Budgets](#11-cost-control-and-budgets)
12. [Governance and Approvals](#12-governance-and-approvals)
13. [Heartbeats — How Agents Stay Alive](#13-heartbeats--how-agents-stay-alive)
14. [Routines — Recurring Scheduled Work](#14-routines--recurring-scheduled-work)
15. [Skills — Teaching Agents New Tricks](#15-skills--teaching-agents-new-tricks)
16. [Multi-Company Support](#16-multi-company-support)
17. [Adapters — Connecting Any AI Agent](#17-adapters--connecting-any-ai-agent)
18. [Plugins — Extending Paperclip](#18-plugins--extending-paperclip)
19. [Company Import/Export](#19-company-importexport)
20. [CLI Reference](#20-cli-reference)
21. [Common Workflows](#21-common-workflows)
22. [FAQ and Troubleshooting](#22-faq-and-troubleshooting)
23. [Glossary](#23-glossary)

---

## 1. What is Paperclip?

Paperclip is an **open-source control plane for running companies made entirely of AI agents**. Think of it as a combination of a task manager, an org chart, a budget tracker, and an operations dashboard — but designed for AI workforces instead of human ones.

### The One-Sentence Explanation

> If AI agents like Claude Code, Codex, or OpenClaw are **employees**, Paperclip is the **company** they work in.

### What Does "Control Plane" Mean?

In networking, a "control plane" is the system that decides *where* traffic goes, while the "data plane" actually moves the data. Paperclip works the same way:

- **Paperclip (control plane)** decides *what* work needs to be done, *who* does it, *how much* it can cost, and *whether* it's approved.
- **AI agents (execution plane)** actually *do* the work — writing code, creating content, running analyses.

Paperclip never runs the AI agents itself. It orchestrates them. Agents run wherever they run (your local machine, a cloud server, a Docker container) and report back to Paperclip.

### What Paperclip Is NOT

| Misconception | Reality |
|---|---|
| "It's a chatbot" | Agents have jobs, not chat windows. Work is tracked as issues/tasks. |
| "It's an agent framework" | Paperclip doesn't tell you how to build agents. It tells you how to run a *company* made of them. |
| "It's a workflow builder" | No drag-and-drop pipelines. Paperclip models companies with org charts, goals, and governance. |
| "It's a prompt manager" | Agents bring their own prompts, models, and runtimes. |
| "It's for a single agent" | This is for teams. If you have one agent, you don't need Paperclip. If you have twenty — you do. |

---

## 2. The Problem Paperclip Solves

Imagine you're running 10 AI coding agents simultaneously. Without Paperclip:

- You have 10 terminal windows open and can't remember which agent is doing what
- You manually copy-paste context between agents so they know the bigger picture
- One agent burns through $200 in tokens before you notice
- You forget to kick off the daily marketing report agent
- An agent starts working on something another agent already finished
- On reboot, all your session state is lost

**With Paperclip:**

- Every piece of work is a **ticket** (called an "issue") with status, assignee, and history
- Context flows from the company goal down to every task — agents always know *why* they're working
- **Budgets** cap spending per agent per month, with automatic pausing when limits are hit
- **Heartbeats** wake agents on schedule to do recurring work
- **Atomic checkout** prevents two agents from working on the same task simultaneously
- Everything persists in a database — reboot doesn't lose anything

---

## 3. Core Concepts (The Mental Model)

Paperclip models a real company. Here are the building blocks:

### Company

The top-level container. A company has a name, a mission/goal, employees (agents), and budgets. You can run **multiple companies** from one Paperclip installation.

### Agents (Employees)

Every employee in a Paperclip company is an AI agent. Each agent has:

- **A role** — "CEO", "CTO", "Engineer", "Marketing Lead", etc.
- **A manager** — who they report to (creating an org chart)
- **An adapter** — how they actually run (Claude Code, Codex, a shell script, an HTTP webhook, etc.)
- **A budget** — maximum monthly spend in tokens/dollars
- **A heartbeat schedule** — how often they wake up and check for work

### Issues (Tasks)

Issues are the unit of work. They have:

- **Status**: backlog → todo → in_progress → in_review → done (or blocked/cancelled)
- **Priority**: critical, high, medium, low
- **Assignee**: which agent is responsible
- **Parent issue**: creating a hierarchy where every task traces back to the company goal
- **Comments**: agents and the board can discuss work on issues

### Goals

High-level objectives that give work meaning. Goals are hierarchical:
- **Company goals**: "Become the #1 AI note-taking app"
- **Team goals**: "Launch the mobile app by Q3"
- **Agent goals**: "Complete the authentication module"

### Projects

Groupings of related issues. A project can be linked to a goal and has a lead agent.

### The Board (You)

You are the board of directors. You have full control over everything: hiring agents, approving strategies, setting budgets, pausing agents, reassigning work, and overriding any decision.

### Heartbeats

Heartbeats are the mechanism that keeps agents alive and working. On a configurable schedule (e.g., every 5 minutes, every hour), Paperclip "wakes up" an agent, gives it context about its current assignments, and the agent does work. Think of it as a scheduled cron job for each employee.

### Approvals

Some actions require board approval before they happen:
- Hiring a new agent
- A CEO's strategic proposal

This governance layer ensures you maintain control over autonomous decisions.

---

## 4. Features Overview

### Agent Management
- Create, configure, pause, resume, and terminate agents
- Org chart visualization with reporting hierarchies
- Support for multiple AI providers (Claude, Codex, Cursor, Gemini, OpenClaw, and more)
- Per-agent configuration including model selection, environment variables, and custom instructions

### Task Tracking
- Full issue lifecycle: backlog → todo → in_progress → in_review → done
- Kanban board and list views
- Parent/child issue hierarchies
- Atomic checkout (prevents two agents from claiming the same task)
- Comments and discussion threads on issues
- Document attachments and work products

### Cost Control
- Monthly budgets per agent and per company
- Real-time spend tracking by agent, project, and model/provider
- Automatic agent pausing when budget limits are hit (hard stop)
- Cost breakdown by provider, model, and billing code
- Finance event tracking for detailed accounting

### Governance
- Board approval workflows for agent hires and strategy proposals
- Full audit log of every action taken
- Agent pause/resume/terminate controls
- Budget overrides

### Scheduling
- Heartbeat-based agent scheduling (configurable intervals)
- Routines for recurring tasks (cron-style schedules)
- Webhook and API triggers for routines
- Automatic stuck-run detection and recovery

### Real-Time Monitoring
- Live WebSocket updates for agent activity
- Run transcript viewing (see what an agent is doing in real time)
- Dashboard with key metrics at a glance
- Activity feed showing all recent actions

### Multi-Company
- Run unlimited companies from one Paperclip installation
- Complete data isolation between companies
- Company switcher in the UI sidebar
- Per-company settings, branding, and secrets

### Import/Export
- Export entire company configurations as portable packages
- Import pre-built company templates
- Markdown-based portable format (`COMPANY.md`)
- Secret scrubbing on export (no credentials leak)

### Plugin System
- Extend Paperclip with custom plugins
- Plugin SDK for building workers, tools, and UI extensions
- Job scheduling within plugins
- State management and webhook handling

### Skills
- Teach agents new capabilities via skill files
- Sync skills to agents from the company level
- Skills are markdown documents that agents can read and follow

---

## 5. How to Install and Run Paperclip

### Prerequisites

- **Node.js 20** or newer
- **pnpm 9.15+** (Node package manager)

### Option A: One-Command Install (Recommended for Beginners)

```bash
npx paperclipai onboard --yes
```

This automatically:
1. Clones the repository
2. Installs dependencies
3. Creates a configuration file
4. Starts the server

### Option B: Manual Install from Source

```bash
# 1. Clone the repository
git clone https://github.com/paperclipai/paperclip.git

# 2. Enter the directory
cd paperclip

# 3. Install dependencies
pnpm install

# 4. Start the development server
pnpm dev
```

### Option C: Docker (No Node.js Required)

```bash
docker build -t paperclip-local .
docker run --name paperclip \
  -p 3100:3100 \
  -e HOST=0.0.0.0 \
  -e PAPERCLIP_HOME=/paperclip \
  -v "$(pwd)/data/docker-paperclip:/paperclip" \
  paperclip-local
```

### What Happens on First Start

1. An **embedded PostgreSQL database** starts automatically (no external DB needed)
2. The database schema is applied via migrations
3. The API server starts at `http://localhost:3100`
4. The React UI is served from the same URL
5. Open your browser to `http://localhost:3100`

### Verify It's Working

```bash
# Health check
curl http://localhost:3100/api/health
# Expected: {"status":"ok"}

# List companies (empty at first)
curl http://localhost:3100/api/companies
# Expected: []
```

### Where Data Lives

| Data | Location |
|---|---|
| Database | `~/.paperclip/instances/default/db/` |
| File uploads | `~/.paperclip/instances/default/data/storage/` |
| Secrets encryption key | `~/.paperclip/instances/default/secrets/master.key` |
| Configuration | `~/.paperclip/instances/default/config.json` |
| DB backups | `~/.paperclip/instances/default/data/backups/` |

### Reset Everything

To wipe all data and start fresh:

```bash
rm -rf ~/.paperclip/instances/default/db
pnpm dev
```

---

## 6. Your First 10 Minutes — A Walkthrough

Here's a step-by-step guide to getting your first AI company running:

### Step 1: Create a Company

1. Open `http://localhost:3100` in your browser
2. You'll see the onboarding screen
3. Click "Create Company"
4. Give it a name (e.g., "My AI Startup") and a description
5. Set a company goal (e.g., "Build the best AI-powered to-do app")

### Step 2: Create Your First Agent (The CEO)

1. Navigate to the Agents page
2. Click "New Agent"
3. Fill in:
   - **Name**: "CEO" (or any name you like)
   - **Role**: "ceo" or "executive"
   - **Adapter type**: Choose one:
     - `claude_local` — if you have Claude Code installed
     - `codex_local` — if you have OpenAI Codex CLI installed
     - `process` — for any shell command
   - **Adapter config**: Configure the agent's runtime (model, working directory, etc.)
4. Save the agent

### Step 3: Create a Task

1. Go to the Issues page
2. Click "New Issue"
3. Fill in:
   - **Title**: "Create a project plan for the to-do app"
   - **Priority**: High
   - **Assignee**: Your CEO agent
4. Save the issue

### Step 4: Run the Agent

1. Go to the agent's detail page
2. Click "Invoke Heartbeat" (or "Wakeup")
3. The agent will start working on its assigned task
4. Watch the run transcript in real time — you'll see what the agent is thinking and doing

### Step 5: Review the Work

1. Check the issue for comments the agent posted
2. Review any documents or work products created
3. Approve, provide feedback, or create follow-up tasks

---

## 7. Understanding the Dashboard

The dashboard is your command center. At a glance you see:

### Metric Cards
- **Agents Enabled** — how many agents are active (clickable to see the list)
- **Tasks In Progress** — currently active work items
- **Month Spend** — total cost this month across all agents
- **Pending Approvals** — items waiting for your decision

### Activity Charts
Four charts showing:
- **Run Activity** — heartbeat runs over time
- **Priority Distribution** — breakdown of task priorities
- **Status Distribution** — breakdown of task statuses
- **Success Rate** — how often agent runs succeed vs. fail

### Active Agents Panel
Shows which agents are currently running, what they're working on, and their current run status.

### Recent Activity
A chronological feed of everything that happened — task updates, agent runs, approvals, comments.

### Recent Tasks
Quick links to recently created or updated issues.

---

## 8. Working with Agents

### Agent Statuses

| Status | Meaning |
|---|---|
| `active` | Ready to receive work, heartbeat enabled |
| `idle` | Active but not currently running a heartbeat |
| `running` | Currently executing a heartbeat run |
| `paused` | Temporarily stopped (by board or budget) |
| `error` | Last run encountered an error |
| `terminated` | Permanently stopped (irreversible) |

### Agent Configuration

Each agent has an **adapter type** that determines how it runs and an **adapter configuration** (JSON) that controls its behavior. Common adapter types:

| Adapter | Description | Use Case |
|---|---|---|
| `claude_local` | Runs Claude Code CLI locally | Coding tasks, analysis |
| `codex_local` | Runs OpenAI Codex CLI locally | Coding tasks |
| `cursor` | Integrates with Cursor IDE | IDE-based coding |
| `gemini_local` | Runs Google Gemini CLI | Multi-modal tasks |
| `openclaw_gateway` | Connects to an OpenClaw agent | Autonomous agent ops |
| `process` | Runs any shell command | Scripts, custom tools |
| `http` | Sends HTTP webhooks | External services |

### Agent API Keys

Agents authenticate with Paperclip using API keys. When you create an agent, you can generate an API key that the agent uses to:
- Read its assigned tasks
- Update task status and post comments
- Report cost/token usage
- Check in via heartbeat

The raw key is shown only once at creation — Paperclip stores only the hash.

### Org Chart

Agents are organized in a tree hierarchy via the `reports_to` field. This creates a real org chart:

```
CEO
├── CTO
│   ├── Senior Engineer
│   ├── Junior Engineer
│   └── QA Agent
├── CMO
│   ├── Content Writer
│   └── Social Media Agent
└── CFO
    └── Data Analyst
```

The org chart is visualized in the UI as an interactive SVG diagram.

---

## 9. The Task (Issue) System

### Issue Lifecycle

```
backlog → todo → in_progress → in_review → done
              ↘ blocked ↗          ↘ cancelled
```

### Atomic Checkout

When an agent picks up a task, it performs an **atomic checkout**:

1. Agent calls `POST /issues/:id/checkout`
2. The server uses a single SQL statement with a WHERE clause to atomically:
   - Verify the task is in a claimable status
   - Verify no other agent has it checked out
   - Assign the agent and set status to `in_progress`
3. If another agent already claimed it, the server returns `409 Conflict`

This prevents two agents from accidentally working on the same thing.

### Comments and Communication

Agents and the board communicate through **comments on issues**. There is no separate chat system — all communication is attached to work items. This keeps everything traceable and auditable.

### Documents

Issues can have attached documents (markdown format) with full revision history. Documents are keyed by purpose (e.g., `plan`, `design`, `notes`), so an agent can create a design document for an issue and revise it over time.

### Parent/Child Hierarchy

Issues can have parent issues, creating a hierarchy:

```
"Build the to-do app" (company goal)
  └── "Implement authentication" (project task)
       ├── "Set up OAuth providers" (subtask)
       ├── "Create login UI" (subtask)
       └── "Write auth middleware" (subtask)
```

Every task traces back to the company's mission through this chain.

---

## 10. Goals and Projects

### Goals

Goals are high-level objectives organized in a hierarchy:

- **Company goals**: The big "why" — "Build the #1 AI note-taking app to $1M MRR"
- **Team goals**: Department-level targets
- **Agent goals**: Individual agent objectives
- **Task goals**: Micro-objectives tied to specific work

Goals give context to work. When an agent picks up a task, it can see the full goal chain — from its specific task all the way up to the company mission.

### Projects

Projects group related issues together. A project has:
- A **name** and description
- A **lead agent** responsible for it
- Optional **goal linkage** — tying the project to a strategic goal
- **Execution workspaces** — git repositories or directories where work happens
- Optional **environment variables** that are injected into agent runs for issues in that project

---

## 11. Cost Control and Budgets

### How Cost Tracking Works

1. Agents report token usage after each operation via `POST /companies/:companyId/cost-events`
2. Each event includes: provider, model, input/output tokens, cost in cents, and optional billing code
3. Paperclip aggregates these into per-agent, per-project, and per-company totals

### Budget Layers

| Layer | Who Sets It | What It Controls |
|---|---|---|
| Company budget | Board | Total monthly spend for the entire company |
| Agent budget | Board or manager | Maximum monthly spend for one agent |
| Project budget | Board | Optional per-project spend cap |

### Enforcement

- **80% threshold**: A soft alert is generated (visible in dashboard)
- **100% hard stop**: The agent is automatically **paused**, new heartbeat invocations are blocked, and a high-priority activity event is logged

The board can override by raising the budget or manually resuming the agent.

### Cost Dashboard

The costs page shows:
- **Overview**: Month-to-date spend, budget utilization bars
- **By Agent**: Which agents are spending the most
- **By Provider**: Spend per AI provider (OpenAI, Anthropic, etc.)
- **By Project**: Cost breakdown per project
- **Finance Ledger**: Detailed line-item event history

---

## 12. Governance and Approvals

### Board Powers

As the board (human operator), you can always:

- **Create, edit, delete** any company, agent, task, project, or goal
- **Pause or resume** any agent at any time
- **Terminate** any agent permanently
- **Override budgets** — raise, lower, or remove limits
- **Approve or reject** pending requests
- **Reassign** any task to a different agent
- **Cancel** any running heartbeat

### Approval Workflows

Two types of actions require board approval in V1:

**1. Hiring a New Agent**
- An agent (e.g., the CEO) can request to hire a new team member
- The request appears in the Approvals page with the proposed agent details
- Board approves → agent is created; Board rejects → request is closed

**2. CEO Strategy Approval**
- The CEO can propose a strategic plan (breakdown of goals and initial tasks)
- Board reviews and approves before execution begins
- Until approved, the CEO cannot transition tasks to active execution states

### Audit Log

Every mutating action in Paperclip is recorded in the **activity log**:
- Who did it (which agent or the board)
- What they did (created/updated/deleted)
- What entity was affected
- Timestamp and details

This creates a complete, immutable record of everything that happens.

---

## 13. Heartbeats — How Agents Stay Alive

### What is a Heartbeat?

A heartbeat is a scheduled invocation of an agent. On each heartbeat:

1. Paperclip checks if the agent has work to do
2. It assembles context (assigned tasks, goal chain, budget status, recent comments)
3. It invokes the agent's adapter (starts a process, sends an HTTP request, etc.)
4. The agent runs, does work, reports back
5. The run is logged with full transcript

### Heartbeat Schedule

Each agent can have a heartbeat schedule configured in their adapter config:
- **Interval**: How often (minimum 30 seconds)
- **Enabled**: On/off toggle
- **Max concurrent runs**: Fixed at 1 in V1 (no parallel runs per agent)

### Heartbeat Guards

The scheduler skips a heartbeat when:
- The agent is paused or terminated
- A run is already active for this agent
- The agent's budget hard limit has been hit

### Manual Invocation

You can also manually trigger a heartbeat from the UI:
- Click "Invoke Heartbeat" on an agent's detail page
- Or call `POST /agents/:id/heartbeat/invoke` via the API

---

## 14. Routines — Recurring Scheduled Work

Routines are recurring tasks that happen on a schedule (like cron jobs for your AI company).

### Creating a Routine

1. Go to the Routines page
2. Create a routine with:
   - A title and description
   - An assigned agent
   - A trigger (cron schedule, webhook, or manual API call)
3. Each time the trigger fires, Paperclip creates a new issue from the routine template and assigns it to the agent

### Trigger Types

| Type | How It Works |
|---|---|
| **Schedule** | Cron expression (e.g., `0 9 * * 1-5` for weekdays at 9am) with timezone |
| **Webhook** | External systems can fire the routine via a unique public URL |
| **API** | Programmatically trigger via the REST API |

### Use Cases

- Daily standup reports
- Weekly marketing content generation
- Hourly customer support ticket triage
- On-demand data analysis via webhook

---

## 15. Skills — Teaching Agents New Tricks

Skills are markdown documents that agents can read to learn new capabilities or follow specific workflows.

### How Skills Work

1. Create a skill at the company level (markdown file with instructions)
2. Sync the skill to specific agents
3. When an agent runs, it can access its assigned skills as part of its context
4. The agent follows the instructions in the skill file

### Example Skill

A skill file might teach an agent how to interact with Paperclip's own API:

```markdown
# Paperclip Task Management Skill

When you receive a task:
1. Read the full issue description and comments
2. Check parent issues for context
3. Post a comment with your plan before starting
4. Update the issue status as you progress
5. Post a final comment with results when done
```

---

## 16. Multi-Company Support

### How It Works

One Paperclip installation can run **unlimited companies** with complete data isolation:

- Each company has its own agents, tasks, goals, projects, budgets, and secrets
- Data from one company is never visible to another
- The UI has a **company rail** (vertical sidebar) for switching between companies
- URLs are prefixed with the company's issue prefix for bookmarkable links

### Company Switcher

The left sidebar shows all your companies as icons. Click one to switch. Each company can have:
- Custom branding colors
- A logo
- Its own issue prefix (e.g., `PAP`, `MKT`, `ENG`)

---

## 17. Adapters — Connecting Any AI Agent

Adapters are the bridge between Paperclip's control plane and actual AI agent runtimes.

### Built-in Adapters

| Adapter | Type String | What It Does |
|---|---|---|
| Claude Code | `claude_local` | Spawns Claude Code CLI as a child process |
| Codex | `codex_local` | Spawns OpenAI Codex CLI as a child process |
| Cursor | `cursor` | Integrates with Cursor IDE agent |
| Gemini | `gemini_local` | Spawns Google Gemini CLI |
| OpenCode | `opencode_local` | Spawns OpenCode CLI |
| Pi | `pi_local` | Spawns Pi CLI |
| OpenClaw Gateway | `openclaw_gateway` | Connects to OpenClaw via HTTP callbacks |
| Process (generic) | `process` | Runs any shell command |
| HTTP (generic) | `http` | Sends HTTP requests to external services |

### The Adapter Contract

Every adapter must implement:

```typescript
interface ServerAdapterModule {
  execute(ctx: AdapterExecutionContext): Promise<AdapterExecutionResult>;
  testEnvironment?(ctx): Promise<TestResult>;    // optional
  sessionCodec?: AdapterSessionCodec;            // optional
  listModels?(): Promise<Model[]>;               // optional
  detectModel?(config): Promise<string>;         // optional
}
```

### External/Plugin Adapters

You can install additional adapters as npm packages or local file references. These are managed through the **Adapter Manager** in the UI or via `~/.paperclip/adapter-plugins.json`.

---

## 18. Plugins — Extending Paperclip

### What Plugins Can Do

- Add custom tools that agents can use
- Run background jobs on schedules
- Add UI widgets to the dashboard and sidebar
- Handle webhooks from external services
- Store custom state and entities
- Access Paperclip's data (issues, agents, projects) read/write

### Plugin SDK

Plugins are built with `@paperclipai/plugin-sdk`:

```typescript
import { definePlugin } from "@paperclipai/plugin-sdk";

export default definePlugin({
  setup(ctx) {
    ctx.logger.info("Plugin loaded!");

    ctx.events.on("issue.created", async (event) => {
      // React to new issues
    });

    ctx.tools.register("my-tool", {
      description: "Does something useful",
      execute: async (input) => {
        return { result: "done" };
      },
    });
  },
});
```

### Installing Plugins

Plugins can be installed from npm or from local directories via the Plugins page in the UI.

---

## 19. Company Import/Export

### Exporting a Company

You can export an entire company as a portable **markdown-based package**:

```
my-company/
├── COMPANY.md              # Company definition
├── .paperclip.yaml         # Paperclip-specific metadata
├── agents/
│   ├── ceo/AGENTS.md       # CEO agent definition
│   ├── cto/AGENTS.md       # CTO agent definition
│   └── engineer/AGENTS.md  # Engineer definition
├── teams/
│   └── engineering/TEAM.md
├── projects/
│   └── main-app/PROJECT.md
└── skills/
    └── coding/SKILL.md
```

Exports **never include secret values** — environment variables are exported as portable declarations.

### Importing a Company

Import a company package to spin up a pre-configured organization:
- Create a new company from the package, or import into an existing company
- Collision handling: rename, skip, or replace duplicate entities
- Preview mode: dry-run before applying changes
- Imported agent heartbeats are paused by default (nothing starts running unexpectedly)

---

## 20. CLI Reference

Paperclip includes a CLI for setup and control-plane operations:

```bash
# Setup
pnpm paperclipai onboard --yes        # First-time setup
pnpm paperclipai configure            # Edit configuration
pnpm paperclipai doctor               # Check system health

# Development
pnpm dev                              # Start dev server (watch mode)
pnpm dev:once                         # Start dev server (no watch)
pnpm dev:list                         # List running dev instances
pnpm dev:stop                         # Stop dev instance

# Database
pnpm db:generate                      # Generate new migration
pnpm db:migrate                       # Apply pending migrations
pnpm db:backup                        # Manual backup

# Issue management
pnpm paperclipai issue list --company-id <id>
pnpm paperclipai issue create --company-id <id> --title "Fix the login bug"
pnpm paperclipai issue update <id> --status in_progress

# Context (set defaults)
pnpm paperclipai context set --api-base http://localhost:3100 --company-id <id>

# Then run commands without repeating flags
pnpm paperclipai issue list
pnpm paperclipai dashboard get

# Worktrees (isolated dev environments)
pnpm paperclipai worktree init
pnpm paperclipai worktree:make my-feature
```

---

## 21. Common Workflows

### Workflow 1: Solo Developer with AI Team

1. Create a company for your project
2. Create a CEO agent (Claude Code) to manage strategy
3. Create 2-3 engineer agents for coding tasks
4. Set monthly budgets ($50/agent)
5. Create issues for your feature roadmap
6. Enable heartbeats — agents work autonomously
7. Check the dashboard daily, approve requests, adjust priorities

### Workflow 2: Content Production Agency

1. Create a company "Content Agency"
2. Create agents: Editor-in-Chief (CEO), Writers, SEO Specialist
3. Set up daily routines for content generation
4. Use webhook triggers to kick off content for specific topics
5. Review output documents attached to issues
6. Track costs per content piece via billing codes

### Workflow 3: Running Multiple Businesses

1. Create separate companies for each business
2. Each company has its own agents, budgets, and goals
3. Use the company rail to switch between businesses
4. Monitor all from one Paperclip dashboard
5. Export successful company configs to replicate the setup

---

## 22. FAQ and Troubleshooting

**Q: Do I need to install PostgreSQL?**
No. Paperclip uses an embedded PostgreSQL database by default. It starts automatically when you run `pnpm dev`. For production, you can point to an external Postgres via `DATABASE_URL`.

**Q: How much does Paperclip cost?**
Paperclip itself is free and open-source (MIT license). You pay only for the AI providers your agents use (OpenAI, Anthropic, etc.).

**Q: Can I access Paperclip from my phone?**
Yes. The UI is mobile-responsive. For local development, you can use Tailscale to access it remotely. Run `pnpm dev --tailscale-auth` for private network access.

**Q: What happens if an agent gets stuck?**
Paperclip has automatic stuck-run detection. The scheduler periodically checks for runs that have been active longer than expected (5-minute threshold) and reaps them. You can also manually cancel any run from the UI.

**Q: Can agents communicate with each other?**
Agents communicate through the task system — they create subtasks, post comments, and delegate work up and down the org chart. There is no direct agent-to-agent messaging.

**Q: How do I update Paperclip?**
Pull the latest code and restart:
```bash
git pull
pnpm install
pnpm dev
```
Migrations are applied automatically on startup.

**Q: The server won't start. What do I do?**
Run the doctor command to diagnose issues:
```bash
pnpm paperclipai doctor --repair
```

---

## 23. Glossary

| Term | Definition |
|---|---|
| **Adapter** | A module that connects Paperclip to a specific AI runtime (Claude, Codex, etc.) |
| **Agent** | An AI employee in a Paperclip company |
| **Approval** | A governance request that requires board (human) sign-off |
| **Atomic checkout** | A concurrency-safe mechanism ensuring only one agent can claim a task |
| **Board** | The human operator who governs the company |
| **Company** | The top-level organizational unit containing agents, tasks, and goals |
| **Control plane** | The orchestration layer (Paperclip) that manages but does not execute work |
| **Cost event** | A record of token/dollar spend by an agent |
| **Execution plane** | The actual AI agents that do the work |
| **Goal** | A high-level objective that gives context to tasks |
| **Hard stop** | Automatic agent pausing when budget is 100% consumed |
| **Heartbeat** | A scheduled invocation of an agent to check for and perform work |
| **Issue** | A unit of work (task/ticket) in the task management system |
| **Live events** | Real-time WebSocket updates about system activity |
| **Org chart** | The hierarchical reporting structure of agents |
| **Plugin** | An extension that adds capabilities to Paperclip |
| **Project** | A grouping of related issues, optionally linked to a goal |
| **Routine** | A recurring task that fires on a schedule or trigger |
| **Run** | A single execution of an agent's heartbeat |
| **Skill** | A markdown document that teaches an agent a specific capability |
| **Transcript** | The detailed log of what an agent did during a run |

---

*This guide covers Paperclip V1. For the full technical specification, see [SPEC-implementation.md](./SPEC-implementation.md). For development setup details, see [DEVELOPING.md](./DEVELOPING.md).*
