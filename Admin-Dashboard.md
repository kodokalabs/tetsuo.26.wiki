# Admin Dashboard

TETSUOBOT includes a self-contained web admin dashboard for real-time management of all agent functions.

**URL:** `http://127.0.0.1:18789/admin`
**Auth:** Gateway bearer token (from `workspace/.gateway-token`)

The dashboard is a single HTML page with embedded CSS and JavaScript — no external dependencies, no CDN calls, no build step.

---

## Accessing the Dashboard

1. Start TETSUOBOT
2. Open `http://127.0.0.1:18789/admin` in your browser
3. Enter your gateway token when prompted (found in `workspace/.gateway-token`)
4. The token is saved in localStorage for convenience

---

## Panels

### 🔒 Security

**Core Security toggles:**
- Sandbox Mode — shell command filtering
- SSRF Protection — internal network blocking
- Prompt Injection Guards — external content wrapping
- Gateway Auth — bearer token requirement
- Audit Logging — tool call logging
- Allow Localhost — local service access

**Limits:**
- Shell timeout, max tool output, gateway rate limit, LLM rate limit, max tool calls per message

**Agent:**
- Autonomy level selector (low/medium/high)
- Agent name

Dangerous toggles show red warning labels. Disabling them triggers a confirmation modal requiring you to type `CONFIRM`.

### 🛠 Tools

**Tool category toggles:**
Each category (shell, file read, file write, web fetch, browser, email, social media, system control) can be independently enabled or disabled. Changes take effect immediately.

**Domain filtering:**
- Allowed domains (whitelist)
- Blocked domains (blacklist)

### 🔌 Integrations

Credential management for all integrations:

- **Email:** IMAP host, port, user, password, SMTP host, SMTP port
- **GitHub:** Personal access token
- **Mastodon:** Instance URL, access token
- **Reddit:** Client ID, client secret, username, password

Credentials are masked in the UI (shows last 4 characters only).

### 📋 Tasks

**Task Queue table:**
- Status badge (color-coded)
- Task title with ID
- Progress bar
- Cost
- Action buttons (Cancel, Resume)
- Filter by status

**Pending Approvals:**
- Each pending approval shown with tool name, risk badge, reasoning, and risk explanation
- One-click Approve / Reject buttons

### 🧠 Agents

**Active Sub-Agents table:**
- Name, role, model, status, token count, cost
- Shows which task each agent is working on

**Model Routes table:**
- Available tiers (fast, balanced, reasoning, local)
- Provider and model for each tier
- Pricing per 1K tokens

### 💰 Costs

**Today's summary:**
- Total spend (large number)
- Call count
- Token count
- Daily budget

**Budget settings:**
- Daily budget input
- Weekly budget input
- Hard stop toggle
- Save button

**Usage history:**
- 14-day table with date, calls, tokens, cost per day

### ⚡ Triggers

**Trigger table:**
- Enable/disable toggle per trigger
- Name, type (badge), fire count, last fired timestamp
- Delete button

If no triggers exist, shows a message suggesting creation via the CLI.

### 📜 Audit

**Log viewer:**
- Date selector dropdown (auto-populated from available log files)
- "Blocked only" filter checkbox
- Scrollable log entries showing timestamp, tool name, and blocked status
- Blocked entries highlighted in red

---

## API Endpoints

The dashboard communicates via REST API endpoints, all under `/admin/api/`:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/settings` | Get all settings (credentials masked) |
| POST | `/api/settings` | Update settings (patch merge) |
| POST | `/api/settings/confirm` | Get confirmation token for dangerous change |
| GET | `/api/tasks` | List all tasks (optional `?status=` filter) |
| GET | `/api/tasks/:id` | Get task details + subtasks |
| POST | `/api/tasks/:id/action` | Pause, resume, cancel, delete a task |
| GET | `/api/approvals` | List all approvals |
| POST | `/api/approvals/:id` | Approve or reject |
| GET | `/api/costs/today` | Today's usage |
| GET | `/api/costs/history` | Historical usage (optional `?days=N`) |
| GET | `/api/costs/config` | Budget configuration |
| POST | `/api/costs/config` | Update budget |
| GET | `/api/triggers` | List all triggers |
| POST | `/api/triggers/:id/toggle` | Enable/disable trigger |
| DELETE | `/api/triggers/:id` | Delete trigger |
| GET | `/api/agents` | Active sub-agents + model routes |
| GET | `/api/audit` | Audit log entries (optional `?date=`) |
| GET | `/api/audit/dates` | Available audit log dates |

All endpoints require the `Authorization: Bearer <token>` header.
