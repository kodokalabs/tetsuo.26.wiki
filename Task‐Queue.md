# Task Queue

TETSUOBOT's task queue provides persistent, crash-recoverable task management with a full state machine, priority ordering, and progress tracking.

---

## Task Lifecycle

```
                    ┌──────────┐
         ┌────────►│  pending  │◄────── resume
         │         └─────┬─────┘
         │               │ start
      resume             ▼
         │         ┌──────────┐
         │    ┌───►│  running  │◄───┐
         │    │    └──┬──┬──┬──┘    │
         │    │       │  │  │       │
         │  retry     │  │  │    approved
         │    │       │  │  │       │
         │    │  ┌────┘  │  └────┐  │
         │    │  ▼       ▼       ▼  │
         │  ┌────┐  ┌────────┐  ┌────────────────┐
         │  │fail│  │complete│  │waiting_approval │
         │  └────┘  └────────┘  └────────────────┘
         │                           │
         │                        rejected
         │                           │
         │         ┌──────────┐      ▼
         └─────────│  paused  │  ┌────────┐
                   └──────────┘  │cancelled│
                        ▲        └────────┘
                        │
                     manual pause / crash recovery
```

### States

| State | Description |
|---|---|
| `pending` | Queued, waiting to be picked up |
| `running` | Currently being executed by the agent or orchestrator |
| `waiting_approval` | Blocked, waiting for user to approve/reject an action |
| `paused` | Manually paused or auto-paused after a crash |
| `completed` | Finished successfully |
| `failed` | Finished with an error |
| `cancelled` | Manually cancelled by user |

---

## Task Structure

Every task contains:

```
Task
├── id                  Unique identifier (UUID)
├── parentId?           If this is a subtask of an orchestrated job
├── title               Short display name
├── description         Detailed instructions
├── status              Current state (see above)
├── priority            low | normal | high | critical
├── progress            0-100 percentage
├── steps[]             Ordered list of steps with individual status
├── currentStepIndex    Which step is active
├── result?             Final output text
├── error?              Error message if failed
├── source              { channel, userId } — who requested it
├── model?              Override: which LLM model to use
├── provider?           Override: which LLM provider
├── usage               { inputTokens, outputTokens, estimatedCost }
├── scratchpad          Agent's working notes (timestamped)
├── tags[]              Labels for filtering
├── createdAt           When the task was created
├── startedAt?          When execution began
├── completedAt?        When it finished
└── updatedAt           Last modification time
```

---

## Creating Tasks

### Via the Agent

Tell TETSUOBOT to do something complex and it will create a task automatically:

```
> Research the top 5 JavaScript frameworks and compare them for my next project

TETSUOBOT: I'll create a task for this — it requires research across multiple sources.
Task created and sent to orchestrator: "JS Framework Comparison" [a1b2c3d4]
The orchestrator will decompose this into subtasks and run them in parallel.
Use `task_status a1b2c3d4` to check progress.
```

### Via the `create_task` Tool

The agent can also programmatically create tasks:

| Parameter | Type | Description |
|---|---|---|
| `title` | string | Short task title |
| `description` | string | What to accomplish |
| `priority` | string | `low`, `normal`, `high`, `critical` |
| `orchestrate` | boolean | Force multi-agent orchestration |
| `tags` | string | Comma-separated tags |

### Via the API

```bash
curl -X POST http://127.0.0.1:18789/admin/api/tasks \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "My Task", "description": "Do the thing"}'
```

---

## Monitoring Tasks

### Chat Commands

```
> /tasks
[running    ] [████████████░░░░░░░░] JS Framework Comparison [a1b2c3d4] $0.032
[completed  ] [████████████████████] Daily Report            [e5f6g7h8] $0.008
[pending    ] [░░░░░░░░░░░░░░░░░░░░] Code Review             [i9j0k1l2] $0.000
```

### Detailed Status

```
> task_status a1b2c3d4

=== Task: JS Framework Comparison ===
ID: a1b2c3d4-...
Status: running | Priority: normal
Progress: [████████████░░░░░░░░] 60%
Created: 2026-02-23T10:00
Started: 2026-02-23T10:00
Cost: $0.0321 (4,280 tokens)

Subtasks (3):
  ✓ [claude-haiku] Research frameworks — 100% $0.0045
  ► [claude-opus] Deep analysis — 45% $0.0231
  ○ [claude-sonnet] Write report — 0% $0.0000

Scratchpad (last 1000 chars):
[10:00:15] Starting task planning...
[10:00:18] Plan created: 3 subtasks across 2 parallel groups
[10:00:23] Executing parallel group A: Research frameworks
[10:01:05] Executing: Deep analysis
```

### Admin Dashboard

The **Tasks** panel shows all tasks in a table with status badges, progress bars, costs, and action buttons (Cancel, Pause, Resume).

---

## Crash Recovery

If TETSUOBOT crashes or is killed while tasks are running:

1. On next startup, `initTaskQueue()` loads all persisted tasks from `workspace/tasks/`
2. Any task with status `running` is automatically set to `paused`
3. A warning is logged: `Task "X" was interrupted — marking as paused`
4. You can resume paused tasks via `/tasks` → `task_action resume`

Task state is written to disk after every status change, so at most one step of work is lost.

---

## Priority System

When multiple tasks are pending, the queue processes them in priority order:

| Priority | Processing Order | Use Case |
|---|---|---|
| `critical` | First | Security alerts, time-sensitive actions |
| `high` | Second | Important user requests |
| `normal` | Third | Standard tasks (default) |
| `low` | Last | Background tasks, maintenance |

---

# Approval Workflow

The approval workflow keeps the user in control when TETSUOBOT wants to do something potentially risky.

---

## How It Works

1. **Agent proposes an action** — during task execution, the agent determines it needs to run a tool that requires approval
2. **Request created** — an `ApprovalRequest` is persisted with the proposed action, risk level, and reasoning
3. **User notified** — the request appears in chat and the dashboard
4. **Agent waits** — the sub-agent's LLM loop pauses (non-blocking; other sub-agents continue)
5. **User decides** — approve or reject via chat command or dashboard
6. **Agent resumes** — if approved, the tool executes; if rejected, the agent finds an alternative

---

## Risk Classification

Each proposed action is classified:

| Risk | Color | Examples | Autonomy Behavior |
|---|---|---|---|
| **Low** | 🟢 Green | `read_file`, `recall`, `system_info` | Auto-approved at medium+ autonomy |
| **Medium** | 🟡 Yellow | `browser_action`, `email_read`, `clipboard_write` | Auto-approved at high autonomy only |
| **High** | 🟠 Orange | `run_shell`, `email_send`, `mastodon_post`, `reddit_post` | Auto-approved at high autonomy only |
| **Critical** | 🔴 Red | Actions flagged by security guard | Always requires approval |

### When Approval Is Required

| Autonomy Level | What Requires Approval |
|---|---|
| **Low** | Everything. Every tool call needs your OK. |
| **Medium** | Write operations: `run_shell`, `write_file`, `email_send`, `mastodon_post`, `reddit_post`, `open_application`, `clipboard_write` |
| **High** | Nothing (unless security guard flags it) |

---

## Approving/Rejecting

### Via Chat

When approval is needed, TETSUOBOT sends a formatted message:

```
🟠 Approval Required [a1b2c3d4]

Action: `run_shell`
Reason: Need to compile the project
Risk: HIGH — Tool run_shell called during autonomous subtask execution

Details: Sub-agent "coder-e5f6g7" wants to use run_shell

Reply with:
  `/approve a1b2c3d4` — proceed
  `/reject a1b2c3d4` — cancel

⏰ Expires: 2026-02-23T10:30
```

Reply with:
- `/approve a1b2c3d4` — the agent proceeds with the action
- `/reject a1b2c3d4` — the agent is told the action was rejected and finds an alternative

### Via Dashboard

The **Tasks** panel has a **Pending Approvals** section showing each request with:
- The proposed tool and its parameters
- The agent's reasoning
- Risk level and explanation
- One-click **Approve** and **Reject** buttons

### Via API

```bash
# Approve
curl -X POST http://127.0.0.1:18789/admin/api/approvals/APPROVAL_ID \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"decision": "approved"}'

# Reject
curl -X POST http://127.0.0.1:18789/admin/api/approvals/APPROVAL_ID \
  -d '{"decision": "rejected"}'
```

---

## Auto-Expiry

Approval requests expire after **30 minutes** if not resolved. When expired:
- The sub-agent receives a rejection
- The request is marked as `expired` in the database
- The agent attempts to find an alternative approach

This prevents tasks from hanging indefinitely if you're away.

---

## Viewing Approval History

```
> /pending
🟠 Approval Required [a1b2c3d4]
Action: `email_send`
...

> check_approvals
(shows all pending approvals with full details)
```

The dashboard's **Tasks** panel shows both pending and historical approvals.
