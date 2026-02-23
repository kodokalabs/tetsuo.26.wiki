# Chat Commands

TETSUOBOT recognizes special commands prefixed with `/` in any chat channel.

---

## Available Commands

| Command | Description | Example |
|---|---|---|
| `/approve <id>` | Approve a pending action | `/approve a1b2c3d4` |
| `/reject <id>` | Reject a pending action | `/reject a1b2c3d4` |
| `/pending` | List all pending approvals | `/pending` |
| `/tasks` | Show task queue with status | `/tasks` |
| `/cost` | Today's token spend | `/cost` |
| `/status` | Agent info and uptime (CLI only) | `/status` |
| `/quit` | Shut down TETSUOBOT (CLI only) | `/quit` |

---

## Approval Commands

When TETSUOBOT needs your approval for an action, it sends a formatted message like:

```
🟠 Approval Required [a1b2c3d4]

Action: `email_send`
Reason: Sending weekly report to team
Risk: HIGH — Tool email_send called during autonomous subtask execution

Reply with:
  /approve a1b2c3d4 — proceed
  /reject a1b2c3d4 — cancel

⏰ Expires: 2026-02-23T10:30
```

You only need the first 8 characters of the ID. The system matches by prefix.

---

## Task Commands

```
> /tasks
[running    ] [████████████░░░░░░░░] Research Project     [a1b2c3d4] $0.032
[completed  ] [████████████████████] Daily Report          [e5f6g7h8] $0.008
[pending    ] [░░░░░░░░░░░░░░░░░░░░] Code Review           [i9j0k1l2] $0.000
[waiting    ] [██████░░░░░░░░░░░░░░] Deploy Script         [m3n4o5p6] $0.015
```

---

## Cost Command

```
> /cost
Today: 47 calls, 28,391 tokens, $0.1823
```

Quick overview of today's LLM usage and spend.

---

## Command Processing

Chat commands are processed **before** the LLM. This means:
- No token cost for commands
- Instant response
- Work even when the LLM budget is exceeded
