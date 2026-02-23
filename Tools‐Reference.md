# Tools Reference

TETSUOBOT has 30+ tools organized into 9 categories. Each tool is individually permission-controlled and security-guarded.

---

## Tool Categories Overview

| Category | Tools | Default | Permission Key |
|---|---|---|---|
| Shell | 1 | ✅ ON | `shell` |
| Files | 3 | ✅ ON | `fileRead`, `fileWrite` |
| Web | 1 | ✅ ON | `webFetch` |
| Browser | 1 | ✅ ON | `browser` |
| Memory | 2 | ✅ Always | — |
| Scheduling | 3 | ✅ Always | — |
| Skills | 2 | ✅ Always | — |
| Email | 3 | ❌ OFF | `email` |
| Social | 8 | ❌ OFF | `socialMedia` |
| System | 7 | ❌ OFF | `systemControl` |
| Tasks | 6 | ✅ Always | — |
| Triggers | 3 | ✅ Always | — |
| Costs | 2 | ✅ Always | — |

---

## Shell

### `run_shell`

Execute a shell command on the local machine.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `command` | string | ✅ | The command to execute |

**Security guards:**
- 20+ regex patterns block dangerous commands (reverse shells, credential theft, fork bombs, base64 evasion, privilege escalation)
- Windows-specific patterns block `format`, `del /s`, `reg delete`, `powershell -enc`
- Output capped at 5 MB
- Timeout: configurable (default 30s)
- API keys stripped from child process environment
- Executable writes (`.exe`, `.bat`, `.ps1`) blocked

**Example:**
```
> Run `ls -la` in the workspace
Agent calls: run_shell({ command: "ls -la" })
→ Returns directory listing
```

---

## Files

### `read_file`

Read the contents of a file in the workspace.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | string | ✅ | Relative path within workspace |

**Security:** Path sandboxed to workspace. Blocks `../`, null bytes, symlink escapes, absolute paths.

### `write_file`

Write content to a file in the workspace.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | string | ✅ | Relative path within workspace |
| `content` | string | ✅ | File content |

**Security:** Same path sandbox. Blocks executable extensions (`.exe`, `.bat`, `.cmd`, `.ps1`, `.vbs`, `.scr`).

### `list_directory`

List files and directories.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `path` | string | ❌ | Relative path (default: workspace root) |

---

## Web

### `web_fetch`

Fetch content from a public URL.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✅ | The URL to fetch |

**Security:** DNS-resolving SSRF validator blocks:
- Private IPs: `10.x`, `172.16-31.x`, `192.168.x`
- Loopback: `127.x`
- Link-local: `169.254.x` (AWS metadata!)
- Non-HTTP schemes: `file://`, `ftp://`, `gopher://`, `data://`
- Domain filtering: `allowedDomains` / `blockedDomains` lists

External content is wrapped with prompt injection boundary markers.

---

## Browser

### `browser_action`

Control a headless Chromium browser.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `action` | string | ✅ | One of: `navigate`, `screenshot`, `click`, `type`, `get_text` |
| `url` | string | For `navigate` | URL to navigate to |
| `selector` | string | For `click`/`type` | CSS selector |
| `text` | string | For `type` | Text to type |

**Security:** Request interception blocks sub-resource loads to internal IPs. The `evaluate` action (arbitrary JS execution) is intentionally removed.

**Example:**
```
> Take a screenshot of the Hacker News front page
Agent calls: browser_action({ action: "navigate", url: "https://news.ycombinator.com" })
Agent calls: browser_action({ action: "screenshot" })
→ Returns screenshot path
```

---

## Memory

### `remember`

Store a long-term memory.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `content` | string | ✅ | What to remember |
| `type` | string | ❌ | `fact`, `preference`, `task`, `note` |
| `tags` | string | ❌ | Comma-separated tags |
| `importance` | number | ❌ | 0-10 scale (default: 5) |

### `recall`

Search long-term memories.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keywords to search |
| `limit` | number | ❌ | Max results (default: 10) |

Returns memories ranked by keyword relevance and importance score.

---

## Scheduling

### `schedule_cron`

Create a recurring job.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Job name |
| `cron` | string | ✅ | Cron expression (e.g., `*/5 * * * *`) |
| `command` | string | ✅ | What to do when triggered |

### `cancel_cron`

Cancel a scheduled job by name.

### `edit_heartbeat`

Add, remove, or list items in the heartbeat checklist (`HEARTBEAT.md`).

| Parameter | Type | Required | Description |
|---|---|---|---|
| `action` | string | ✅ | `add`, `remove`, or `list` |
| `task` | string | For add/remove | Task description |

---

## Skills

### `list_skills`

Show all loaded skills with names, descriptions, and trigger patterns.

### `create_skill`

Write a new SKILL.md file to extend the agent's capabilities.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | string | ✅ | Skill name |
| `description` | string | ✅ | What the skill does |
| `instructions` | string | ✅ | Natural-language instructions |
| `triggers` | string | ❌ | Comma-separated trigger keywords |

---

## Email

> ⚠️ Requires `toolPermissions.email: true` and configured IMAP/SMTP credentials.

### `email_read`

Fetch recent or unread emails.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `folder` | string | ❌ | Mailbox folder (default: INBOX) |
| `limit` | number | ❌ | Max emails to fetch (default: 10, max: 50) |
| `unreadOnly` | boolean | ❌ | Only unread emails |

Returns: sender, subject, date, and text preview for each email.

### `email_search`

Search emails by criteria.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `from` | string | ❌ | Sender email or name |
| `subject` | string | ❌ | Subject text |
| `since` | string | ❌ | Date (YYYY-MM-DD) |
| `before` | string | ❌ | Date (YYYY-MM-DD) |

### `email_send`

Send an email.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `to` | string | ✅ | Recipient email(s), comma-separated |
| `subject` | string | ✅ | Email subject |
| `body` | string | ✅ | Email body |
| `cc` | string | ❌ | CC recipients |

**Security:** Email address format validation. Content wrapped with prompt injection markers.

---

## Social Media

> ⚠️ Requires `toolPermissions.socialMedia: true` and configured API tokens.

### GitHub (5,000 requests/hour with token)

**`github_repos`** — List your repos or search public repos.

| Parameter | Type | Description |
|---|---|---|
| `search` | string | Search query (omit for own repos) |
| `limit` | number | Max results (default: 10) |

**`github_issues`** — List or create issues.

| Parameter | Type | Description |
|---|---|---|
| `repo` | string | Repository name (`owner/repo`) |
| `action` | string | `list` or `create` |
| `title` | string | Issue title (for create) |
| `body` | string | Issue body (for create) |

**`github_pr`** — List pull requests.

| Parameter | Type | Description |
|---|---|---|
| `repo` | string | Repository name |
| `state` | string | `open`, `closed`, `all` |

### Mastodon (no rate limit for basic use)

**`mastodon_timeline`** — Read home timeline.
**`mastodon_post`** — Post a toot.

| Parameter | Type | Description |
|---|---|---|
| `status` | string | Toot content |
| `visibility` | string | `public`, `unlisted`, `private`, `direct` |

**`mastodon_notifications`** — Check notifications.

### Reddit (60 requests/minute)

**`reddit_read`** — Read subreddit posts.

| Parameter | Type | Description |
|---|---|---|
| `subreddit` | string | Subreddit name (omit for front page) |
| `sort` | string | `hot`, `new`, `top`, `rising` |
| `limit` | number | Max posts (default: 10) |

**`reddit_post`** — Submit a text post.

| Parameter | Type | Description |
|---|---|---|
| `subreddit` | string | Target subreddit |
| `title` | string | Post title |
| `text` | string | Post body |

**`reddit_inbox`** — Check messages and replies.

---

## System Control

> ⚠️ **HIGHEST RISK.** Requires `toolPermissions.systemControl: true`. Gives the agent OS-level access.

All system tools are cross-platform (Windows PowerShell / macOS osascript / Linux xdotool+xclip).

### `clipboard_read` / `clipboard_write`

Read from or write to the system clipboard.

### `send_notification`

Display a desktop toast notification.

| Parameter | Type | Description |
|---|---|---|
| `title` | string | Notification title |
| `message` | string | Notification body |

### `open_application`

Launch an application by name.

| Parameter | Type | Description |
|---|---|---|
| `name` | string | Application name (e.g., "notepad", "calculator") |

### `open_url`

Open a URL in the default web browser.

### `list_processes`

List running processes with PID, name, and optional filtering.

### `system_info`

Get OS name, CPU, RAM, disk usage, hostname, and uptime.

### `take_screenshot`

Capture the entire desktop to a file.

| Parameter | Type | Description |
|---|---|---|
| `path` | string | Output file path (default: workspace/screenshot.png) |

---

## Task Management

### `create_task`

Create a tracked task, optionally with multi-agent orchestration.

| Parameter | Type | Description |
|---|---|---|
| `title` | string | Short task title |
| `description` | string | Detailed instructions |
| `priority` | string | `low`, `normal`, `high`, `critical` |
| `orchestrate` | boolean | Force orchestration |
| `tags` | string | Comma-separated tags |

### `task_status`

Check task progress, subtasks, costs, and scratchpad.

### `task_action`

Manage a task: `pause`, `resume`, `cancel`, or add a `note`.

### `check_approvals`

List pending approval requests.

### `resolve_approval`

Approve or reject a pending request.

### `agent_status`

Show active sub-agents and available model routes.

---

## Triggers

### `create_trigger`

Create a new event trigger.

| Parameter | Type | Description |
|---|---|---|
| `type` | string | `file_watch`, `webhook`, `cron`, `calendar`, `email_watch` |
| `name` | string | Human-readable name |
| `config` | object | Type-specific configuration |
| `actionType` | string | `message` or `task` |
| `actionContent` | string | Message text or task description |

### `list_triggers` / `delete_trigger`

List all triggers or delete by ID.

---

## Cost Management

### `cost_report`

Show token usage and costs over recent days.

| Parameter | Type | Description |
|---|---|---|
| `days` | number | Days to show (default: 7) |

### `set_budget`

Configure daily/weekly cost limits.

| Parameter | Type | Description |
|---|---|---|
| `dailyBudget` | number | Max $/day (0 = unlimited) |
| `weeklyBudget` | number | Max $/week (0 = unlimited) |
| `hardStop` | boolean | Block LLM calls when exceeded |
