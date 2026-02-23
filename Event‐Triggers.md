# Event Triggers

Event triggers make TETSUOBOT reactive — the agent responds to real-world events, not just chat messages. When a trigger fires, it can send a message to a chat channel or create an intelligent task for the agent to handle.

---

## Trigger Types

| Type | What Fires It | Example Use Case |
|---|---|---|
| `file_watch` | A file is created, modified, or deleted in a watched directory | Auto-organize downloads, rebuild on code change |
| `webhook` | An HTTP POST is received on a configured endpoint | GitHub push notification, CI/CD callback |
| `cron` | A cron schedule ticks | Daily digest, hourly health check |
| `calendar` | An event is approaching in your calendar | Pre-meeting briefing, deadline reminders |
| `email_watch` | A new email matches your filter criteria | Alert on emails from boss, auto-file invoices |

---

## Creating Triggers

### Via Chat

Ask TETSUOBOT to create a trigger:

```
> Set up a file watcher on my downloads folder that notifies me when new PDFs arrive

TETSUOBOT: I'll create a file watch trigger for that.
[uses create_trigger tool]
Trigger created: "PDF Downloads Watcher" (file_watch) [a1b2c3d4]
```

### Via the `create_trigger` Tool

The agent uses this tool with these parameters:

| Parameter | Type | Description |
|---|---|---|
| `type` | string | Trigger type (see above) |
| `name` | string | Human-readable name |
| `config` | object | Type-specific configuration (see below) |
| `actionType` | string | `message` (send alert) or `task` (create intelligent task) |
| `actionContent` | string | The message text or task description |

---

## Type-Specific Configuration

### `file_watch`

| Config Key | Type | Description |
|---|---|---|
| `path` | string | Directory to watch (relative to workspace, or absolute) |
| `pattern` | string | Regex pattern to filter filenames (optional) |

**Example:** Watch for new `.log` files in the workspace:
```json
{
  "type": "file_watch",
  "name": "Log File Monitor",
  "config": { "path": ".", "pattern": "\\.log$" },
  "actionType": "task",
  "actionContent": "A new log file appeared. Read it and summarize any errors."
}
```

### `webhook`

| Config Key | Type | Description |
|---|---|---|
| `path` | string | URL path (default: `/<first-8-chars-of-id>`) |
| `secret` | string | Shared secret for verification (optional) |

TETSUOBOT runs a webhook server on port **18790**. Send POST requests to:
```
http://127.0.0.1:18790/<path>
```

If `secret` is set, include it as the `x-webhook-secret` header.

**Example:** GitHub webhook:
```json
{
  "type": "webhook",
  "name": "GitHub Push",
  "config": { "path": "/github", "secret": "my-secret-123" },
  "actionType": "task",
  "actionContent": "A new push was received on GitHub. Summarize the changes."
}
```

Then configure your GitHub repo webhook to point at `http://YOUR_IP:18790/github`.

### `cron`

| Config Key | Type | Description |
|---|---|---|
| `cron` | string | Standard cron expression |

**Cron expression format:** `minute hour day-of-month month day-of-week`

| Expression | Meaning |
|---|---|
| `*/5 * * * *` | Every 5 minutes |
| `0 9 * * 1-5` | 9 AM weekdays |
| `0 0 * * 0` | Midnight every Sunday |
| `0 */6 * * *` | Every 6 hours |

**Example:** Daily morning briefing:
```json
{
  "type": "cron",
  "name": "Morning Briefing",
  "config": { "cron": "0 8 * * 1-5" },
  "actionType": "task",
  "actionContent": "Generate a morning briefing: check email for urgent items, summarize calendar for today, check GitHub for overnight PRs."
}
```

### `calendar`

| Config Key | Type | Description |
|---|---|---|
| `icalUrl` | string | Public iCal URL for your calendar |
| `pollMinutes` | number | How often to check (default: 15) |

Works with any iCal feed — Google Calendar, Outlook, Apple Calendar. The trigger fires when an event is starting within the next poll window.

**Getting your iCal URL:**
- **Google Calendar:** Settings → Calendar settings → Secret address in iCal format
- **Outlook:** Calendar → Shared Calendars → Publish to ICS

**Example:**
```json
{
  "type": "calendar",
  "name": "Meeting Prep",
  "config": { "icalUrl": "https://calendar.google.com/calendar/ical/YOUR_ID/basic.ics", "pollMinutes": 15 },
  "actionType": "task",
  "actionContent": "A meeting is coming up soon. Research the attendees and prepare a brief context summary."
}
```

### `email_watch`

| Config Key | Type | Description |
|---|---|---|
| `pollMinutes` | number | How often to check (default: 5) |
| `fromFilter` | string | Only trigger for emails from this address/domain |
| `subjectFilter` | string | Only trigger when subject contains this text |

> Requires email integration to be configured (IMAP credentials in settings).

**Example:** Alert when boss emails about urgent matters:
```json
{
  "type": "email_watch",
  "name": "Urgent Boss Emails",
  "config": { "pollMinutes": 2, "fromFilter": "boss@company.com", "subjectFilter": "urgent" },
  "actionType": "message",
  "actionContent": "🚨 Urgent email from boss detected!"
}
```

---

## Trigger Actions

When a trigger fires, it performs one of two actions:

### `message` — Send an Alert

Sends the `actionContent` text to the configured chat channel along with the trigger payload. Simple, fast, no LLM call needed.

### `task` — Create an Intelligent Task

Passes the trigger event (including payload data) to TETSUOBOT's agent loop for intelligent processing. The agent sees the trigger name, payload, and your action description, then decides what to do.

This is more powerful but costs LLM tokens for each trigger fire.

---

## Managing Triggers

### List All Triggers

```
> list_triggers
[✓] Morning Briefing (cron) — fired 12 times, last: 2026-02-23T08:00 [a1b2c3d4]
[✓] PDF Downloads (file_watch) — fired 3 times, last: 2026-02-22T15:30 [e5f6g7h8]
[✗] GitHub Push (webhook) — fired 0 times [i9j0k1l2]
```

### Enable/Disable

Toggle via the admin dashboard's **Triggers** panel, or:

```bash
curl -X POST http://127.0.0.1:18789/admin/api/triggers/TRIGGER_ID/toggle \
  -H "Authorization: Bearer TOKEN" \
  -d '{"enabled": false}'
```

### Delete

```
> delete_trigger a1b2
Deleted trigger: "Morning Briefing"
```

---

## Trigger Payload

When a trigger fires, it passes a payload to the action. The payload varies by type:

| Type | Payload Contents |
|---|---|
| `file_watch` | `{ eventType, filename, path }` |
| `webhook` | `{ method, headers, body }` |
| `cron` | `{ scheduledTime }` |
| `calendar` | `{ summary, start, end, description }` |
| `email_watch` | `{ uid, from, subject, date }` |

For `task` actions, this payload is included in the agent's context so it can make intelligent decisions based on the actual data.
