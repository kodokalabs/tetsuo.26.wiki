# Architecture

This page describes TETSUOBOT's internal design, module relationships, and data flow.

---

## High-Level Overview

```
                      User
                   ┌───┴───┐
              Telegram  Discord  CLI  WebSocket
                   └───┬───┘
                       │
          ┌────────────┴────────────────────────────┐
          │        Gateway (Express + WS)            │
          │   Auth · Rate Limit · Security Headers   │
          │   Port 18789                             │
          ├────────────────┬────────────────────┐    │
          │  /admin        │  /api/*            │    │
          │  Dashboard     │  REST + WS         │    │
          └───────┬────────┴────────────────────┘    │
                  │                                   │
         ┌────────┴──────────┐                       │
         │    Agent Loop     │◄──── Event Bus ◄──────┘
         │                   │
         │  1. Chat Commands │
         │  2. Budget Check  │
         │  3. LLM Call      │
         │  4. Tool Execution│
         │  5. Loop / Return │
         └─────────┬─────────┘
                   │
     ┌─────────────┼─────────────┐
     ▼             ▼             ▼
  LLM Provider   Tool Registry  Orchestrator
  (per-call       (30+ tools)   (decompose →
   model                         route →
   override)                     parallel)
     │                              │
     ├── Anthropic                  ├── Planner (LLM)
     ├── OpenAI                     ├── Router (complexity → model)
     └── Ollama                     └── Sub-Agents (concurrent)
                                         │
                              ┌──────────┼──────────┐
                              ▼          ▼          ▼
                           Haiku     Sonnet      Opus / Ollama
                           (fast)   (balanced)   (reasoning/local)
```

---

## Module Map

TETSUOBOT is organized into 12 functional modules across 26 TypeScript source files:

### Core (`src/`)

| File | Purpose |
|---|---|
| `index.ts` | Entry point. Initializes all modules, wires event handlers, starts services |
| `types.ts` | All TypeScript type definitions (50+ interfaces) |
| `config.ts` | Reads `.env` and exports typed configuration objects |
| `events.ts` | Typed pub/sub event bus (singleton `AgentEventBus`) |

### Gateway (`src/gateway/`)

| File | Purpose |
|---|---|
| `server.ts` | Express HTTP server + WebSocket. Auth middleware, rate limiting, CORS, security headers. Mounts admin dashboard at `/admin` |
| `agent.ts` | The core agent loop. Processes messages through chat command handler → budget check → LLM → tool execution cycle. Also handles heartbeats and trigger events |

### Orchestrator (`src/orchestrator/`)

| File | Purpose |
|---|---|
| `planner.ts` | Task decomposition engine. Sends tasks to LLM for breakdown into subtasks with roles, model tiers, and parallel groups. Runs sub-agents concurrently, tracks each one's costs, and synthesizes results |
| `router.ts` | Model selection logic. Maps subtask complexity/privacy to the optimal provider and model. Auto-downgrades when budget is low |

### Tasks (`src/tasks/`)

| File | Purpose |
|---|---|
| `queue.ts` | Persistent task state machine. CRUD operations, state transitions, progress tracking, crash recovery. Stored as JSON in `workspace/tasks/` |
| `approvals.ts` | Approval workflow. Creates pending requests, waits for resolution via chat commands or dashboard, auto-expires stale requests |
| `costs.ts` | Token counting and cost tracking. Per-call, per-model, per-day breakdowns. Configurable budgets with optional hard stops |

### Tools (`src/tools/`)

| File | Purpose |
|---|---|
| `registry.ts` | Tool registration and execution. Built-in core tools: shell, files, browser, web, memory, scheduling, skills |
| `tasks.ts` | Task, orchestration, approval, and agent monitoring tools |
| `system.ts` | OS-level tools: clipboard, notifications, apps, screenshots |
| `email.ts` | IMAP/SMTP email tools: read, search, send |
| `social.ts` | Social media tools: GitHub, Mastodon, Reddit |

### Triggers (`src/triggers/`)

| File | Purpose |
|---|---|
| `engine.ts` | Event trigger system. File watchers, webhook HTTP server, cron jobs, calendar iCal polling, email polling. Fires events through the event bus |

### Security (`src/security/`)

| File | Purpose |
|---|---|
| `guard.ts` | Auth middleware, SSRF validator (DNS-resolving), shell command filter (20+ regex patterns), audit logger, environment stripping |
| `settings.ts` | Runtime settings manager. Loads/saves `settings.json`, deep-merge for schema evolution, confirmation tokens for dangerous changes |

### Admin (`src/admin/`)

| File | Purpose |
|---|---|
| `dashboard.ts` | Self-contained HTML/CSS/JS admin UI. REST API endpoints for all management functions. 8 tabs: security, tools, integrations, tasks, agents, costs, triggers, audit |

### Other Modules

| File | Purpose |
|---|---|
| `llm/provider.ts` | Unified LLM interface with per-call provider/model override for sub-agents |
| `channels/adapters.ts` | Telegram, Discord, CLI, WebSocket adapters with common `ChannelAdapter` interface |
| `memory/store.ts` | Markdown-based persistent memory: conversation threads with auto-summarization, long-term facts with keyword search |
| `skills/loader.ts` | SKILL.md parser and loader. Injects skill instructions into LLM system prompt |
| `heartbeat/scheduler.ts` | Cron-based heartbeat. Reads HEARTBEAT.md checklist, asks LLM if action needed |
| `utils/logger.ts` | Colored, module-tagged logger |

---

## Data Flow: Processing a Message

Here's what happens when a user sends "Research the latest AI safety papers and write a summary report":

```
1. CHANNEL receives message
   └─► eventBus.emit('message_received')

2. INDEX routes to handleInboundMessage()
   └─► agent.processMessage()

3. AGENT LOOP
   ├── Check chat commands (/approve, /reject, etc.) → not a command
   ├── Budget check → canMakeCall() → OK
   ├── Load conversation thread from memory
   ├── Build system prompt (memories, skills, settings, costs)
   ├── Add user message to thread
   │
   ├── ITERATION 1: Call LLM
   │   ├── LLM responds with tool_use: create_task
   │   ├── Execute tool: create_task("Research AI safety papers", orchestrate=true)
   │   │
   │   └── ORCHESTRATOR activates:
   │       ├── PLANNER sends task to LLM for decomposition
   │       │   └── Returns 4 subtasks:
   │       │       A1: "Search recent AI safety papers" (fast, group A)
   │       │       A2: "Search AI alignment research" (fast, group A)
   │       │       B1: "Analyze and compare findings" (reasoning, group B)
   │       │       C1: "Write summary report" (balanced, group C)
   │       │
   │       ├── ROUTER assigns models:
   │       │   A1 → Haiku (complexity: 3, fast tier)
   │       │   A2 → Haiku (complexity: 3, fast tier)
   │       │   B1 → Opus (complexity: 9, reasoning tier)
   │       │   C1 → Sonnet (complexity: 6, balanced tier)
   │       │
   │       ├── EXECUTE Group A (parallel):
   │       │   ├── Sub-agent "researcher-a1" → Haiku → web_fetch tools → results
   │       │   └── Sub-agent "researcher-a2" → Haiku → web_fetch tools → results
   │       │   (Both run simultaneously)
   │       │
   │       ├── EXECUTE Group B (sequential, depends on A):
   │       │   └── Sub-agent "reviewer-b1" → Opus → analysis → results
   │       │
   │       ├── EXECUTE Group C (sequential, depends on B):
   │       │   └── Sub-agent "writer-c1" → Sonnet → write_file → report.md
   │       │
   │       ├── SYNTHESIZE: Coordinator LLM call combines all results
   │       └── Task marked as completed
   │
   ├── ITERATION 2: LLM sees task result, generates final response
   │   └── "I've completed the research. Here's what I found..."
   │
   └── Save thread, return response

4. CHANNEL sends reply to user
```

---

## Event Bus

All modules communicate through a typed event bus. Events are fire-and-forget, with handlers that can be sync or async.

### Event Types

| Event | Emitted By | Listened By |
|---|---|---|
| `message_received` | Channels | Index (routes to agent) |
| `message_sent` | Agent | Channels (delivers message) |
| `tool_called` | Tool Registry | Dashboard (live updates) |
| `tool_result` | Tool Registry | Dashboard |
| `heartbeat_tick` | Scheduler | Index (routes to agent) |
| `skill_loaded` | Skill Loader | Logger |
| `task_created` | Task Queue | Dashboard |
| `task_updated` | Task Queue | Dashboard |
| `task_completed` | Task Queue | Dashboard |
| `approval_requested` | Approvals | Dashboard, Channels |
| `approval_resolved` | Approvals | Orchestrator (resumes waiting sub-agent) |
| `subtask_spawned` | Orchestrator | Dashboard |
| `trigger_fired` | Trigger Engine | Index (routes to agent) |
| `error` | Any module | Logger, Dashboard |

---

## Persistence Model

TETSUOBOT stores all state as human-readable files in the workspace directory:

```
workspace/
├── .gateway-token           # 256-bit auth token (auto-generated)
├── settings.json            # Runtime-mutable settings
├── triggers.json            # Event trigger definitions
├── costs.json               # Daily usage history
├── cost-config.json         # Budget configuration
├── HEARTBEAT.md             # Heartbeat checklist
├── memory/
│   ├── conversations/       # Per-user conversation threads (JSON)
│   └── facts/               # Long-term memories (Markdown + YAML frontmatter)
├── tasks/                   # Task state (one JSON per task)
├── approvals/               # Approval requests (one JSON per request)
├── skills/                  # SKILL.md files
└── logs/
    └── audit-YYYY-MM-DD.jsonl  # Daily audit logs
```

Everything is inspectable with a text editor, greppable, and Git-backupable. No databases required.

---

## Startup Sequence

```
main()
  ├── printBanner()
  ├── Create workspace directories
  ├── initAuditLog()
  ├── loadSettings()           ← Tier 2 config
  ├── initTaskQueue()          ← Restore persisted tasks
  ├── initApprovalQueue()      ← Expire stale approvals
  ├── initCostTracker()        ← Load today's usage
  ├── initModelRouter()        ← Detect available models
  ├── initTriggers()           ← Start file watchers, cron, etc.
  ├── loadSkills()             ← Parse workspace/skills/*.md
  ├── Wire event handlers
  ├── Start Telegram adapter
  ├── Start Discord adapter
  ├── startHeartbeat()
  ├── startGateway()           ← HTTP + WS + Admin dashboard
  └── startCLI()               ← Interactive prompt
```

---

## Shutdown Sequence

Triggered by `SIGINT`, `SIGTERM`, or the `/quit` command:

```
shutdown()
  ├── stopHeartbeat()          ← Cancel cron jobs
  ├── stopAllTriggers()        ← Close file watchers, webhook server
  ├── closeAuditLog()          ← Flush and close log file
  └── process.exit(0)
```

Tasks in progress are written to disk before exit and resume as "paused" on next startup.
