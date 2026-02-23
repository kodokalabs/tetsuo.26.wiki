# API Reference

TETSUOBOT's gateway exposes a REST API and WebSocket endpoint for programmatic control.

**Base URL:** `http://127.0.0.1:18789`
**Auth:** All endpoints (except `/health`) require `Authorization: Bearer <token>` header.

---

## Health

### `GET /health`

No authentication required. Returns agent status.

**Response:**
```json
{ "status": "ok", "agent": "TETSUOBOT", "uptime": 3600 }
```

---

## Messages

### `POST /api/message`

Send a message to the agent and get a response.

**Request:**
```json
{
  "text": "Hello, what can you do?",
  "userId": "api-user",
  "channel": "webchat"
}
```

**Response:**
```json
{
  "reply": "I can help you with...",
  "usage": { "inputTokens": 1234, "outputTokens": 567 }
}
```

---

## Settings

### `GET /admin/api/settings`

Returns all runtime settings (credentials masked).

### `POST /admin/api/settings`

Update settings with a patch merge.

**Request:**
```json
{
  "patch": { "autonomyLevel": "high" },
  "confirmToken": "..." 
}
```

The `confirmToken` is required only for dangerous changes. Obtain it from:

### `POST /admin/api/settings/confirm`

**Request:**
```json
{ "dangerKey": "autonomyLevel" }
```

**Response:**
```json
{ "token": "hmac-based-token..." }
```

---

## Tasks

### `GET /admin/api/tasks`

List all tasks. Optional query: `?status=running`

### `GET /admin/api/tasks/:id`

Get task details including subtasks.

### `POST /admin/api/tasks/:id/action`

Manage a task.

**Request:**
```json
{ "action": "cancel" }
```

Actions: `cancel`, `pause`, `resume`, `delete`

---

## Approvals

### `GET /admin/api/approvals`

List all approvals (pending and resolved).

### `POST /admin/api/approvals/:id`

Resolve an approval.

**Request:**
```json
{ "decision": "approved" }
```

---

## Costs

### `GET /admin/api/costs/today`

Today's usage summary.

### `GET /admin/api/costs/history?days=30`

Historical daily usage.

### `GET /admin/api/costs/config`

Current budget configuration.

### `POST /admin/api/costs/config`

Update budget.

**Request:**
```json
{ "dailyBudget": 5.0, "hardStop": true }
```

---

## Triggers

### `GET /admin/api/triggers`

List all triggers.

### `POST /admin/api/triggers/:id/toggle`

**Request:**
```json
{ "enabled": false }
```

### `DELETE /admin/api/triggers/:id`

Delete a trigger.

---

## Agents

### `GET /admin/api/agents`

Active sub-agents and model routes.

**Response:**
```json
{
  "agents": [
    {
      "id": "...", "name": "researcher-a1b2", "role": "researcher",
      "provider": "anthropic", "model": "claude-haiku-4-5",
      "status": "busy", "currentTaskId": "...",
      "usage": { "inputTokens": 2451, "outputTokens": 890, "estimatedCost": 0.0023 }
    }
  ],
  "routes": [
    { "tier": "fast", "provider": "anthropic", "model": "claude-haiku-4-5", "costPer1kInput": 0.0008, "costPer1kOutput": 0.004 }
  ]
}
```

---

## Audit

### `GET /admin/api/audit?date=2026-02-23`

Audit log entries for the specified date. Returns last 200 entries, newest first.

### `GET /admin/api/audit/dates`

List available audit log dates.

---

## WebSocket

### `ws://127.0.0.1:18789`

Real-time event stream.

**Authentication:**
```json
{ "type": "auth", "token": "YOUR_TOKEN" }
```

**Events broadcast:**
- `tool_called` — tool name and input preview
- `tool_result` — tool name and result preview
- `task_created`, `task_updated`, `task_completed`
- `approval_requested`, `approval_resolved`
- `trigger_fired`
- `error`

Events are sanitized: full tool inputs/outputs are truncated to previews.
