# Configuration

TETSUOBOT uses a **two-tier configuration system**:

1. **`.env`** — Static bootstrap config loaded at startup. Contains API keys, provider selection, and channel tokens. Cannot be changed without restarting.
2. **`workspace/settings.json`** — Runtime-mutable settings that can be changed via the admin dashboard or API without restarting. Contains security toggles, tool permissions, integration credentials, and agent behavior.

**Precedence:** `settings.json` (runtime) → `.env` (bootstrap) → hardcoded defaults.

---

## Tier 1: Environment Variables (`.env`)

Create this file in the project root. The setup wizard generates it automatically.

### LLM Provider (required — at least one)

| Variable | Description | Example |
|---|---|---|
| `LLM_PROVIDER` | Active provider: `anthropic`, `openai`, or `ollama` | `anthropic` |
| `ANTHROPIC_API_KEY` | Anthropic API key | `sk-ant-api03-...` |
| `ANTHROPIC_MODEL` | Anthropic model name | `claude-sonnet-4-5-20250929` |
| `OPENAI_API_KEY` | OpenAI API key | `sk-proj-...` |
| `OPENAI_MODEL` | OpenAI model name | `gpt-4o` |
| `OLLAMA_MODEL` | Ollama model name | `llama3.1` |
| `OLLAMA_BASE_URL` | Ollama server URL | `http://127.0.0.1:11434` |

> **Multi-agent tip:** Configure multiple providers. TETSUOBOT's model router can send different subtasks to different providers simultaneously. For example, set `LLM_PROVIDER=anthropic` as primary and also provide `OPENAI_API_KEY` — the router will use OpenAI for fast tasks and Anthropic for complex reasoning.

### Agent Identity

| Variable | Description | Default |
|---|---|---|
| `AGENT_NAME` | Display name in chat and logs | `TETSUOBOT` |
| `AUTONOMY_LEVEL` | `low`, `medium`, or `high` | `medium` |
| `MAX_TOOL_CALLS` | Maximum tool iterations per message | `20` |
| `WORKSPACE_DIR` | Path to workspace directory | `./workspace` |

### Autonomy Levels Explained

| Level | Behavior |
|---|---|
| **Low** | Every tool call requires user approval. The agent asks before doing anything. Safest but slowest. |
| **Medium** | Read-only actions (file reads, web fetches, memory recalls) execute automatically. Write actions (file writes, shell commands, sends) require approval. Good balance for daily use. |
| **High** | Full autonomy. The agent executes everything without asking. Only truly irreversible actions with major consequences prompt for confirmation. Use with strong security settings. |

### Chat Channels

| Variable | Description |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Telegram bot token from @BotFather |
| `TELEGRAM_ALLOWED_USERS` | Comma-separated Telegram user IDs (empty = anyone can message) |
| `DISCORD_BOT_TOKEN` | Discord bot token |
| `DISCORD_ALLOWED_USERS` | Comma-separated Discord user IDs |

> **Security warning:** If you leave `TELEGRAM_ALLOWED_USERS` or `DISCORD_ALLOWED_USERS` empty, anyone who discovers your bot can control it. Always set these in production.

### Gateway

| Variable | Description | Default |
|---|---|---|
| `GATEWAY_HOST` | Bind address | `127.0.0.1` |
| `GATEWAY_PORT` | HTTP/WS port | `18789` |

### Heartbeat

| Variable | Description | Default |
|---|---|---|
| `HEARTBEAT_ENABLED` | Enable proactive behavior | `true` |
| `HEARTBEAT_INTERVAL` | Cron expression for heartbeat | `*/30 * * * *` (every 30 min) |
| `HEARTBEAT_CHANNEL` | Channel for heartbeat messages | `telegram` |

### Security

| Variable | Description | Default |
|---|---|---|
| `SANDBOX_ENABLED` | Shell command filtering | `true` |
| `AUDIT_LOG_ENABLED` | Log all tool calls | `true` |

---

## Tier 2: Runtime Settings (`workspace/settings.json`)

These settings can be modified at runtime via:
- The **admin dashboard** at `http://127.0.0.1:18789/admin`
- The **REST API** at `POST /admin/api/settings`
- Directly editing the JSON file (takes effect on next read)

Changes apply **immediately** without restarting TETSUOBOT.

### Settings Schema

```json
{
  "agentName": "TETSUOBOT",
  "autonomyLevel": "medium",

  "sandboxEnabled": true,
  "ssrfProtectionEnabled": true,
  "promptInjectionGuards": true,
  "gatewayAuthEnabled": true,
  "auditLogEnabled": true,
  "allowLocalhost": false,

  "shellTimeoutMs": 30000,
  "maxToolOutputChars": 50000,
  "maxBodySizeBytes": 1048576,
  "gatewayRateLimitPerMin": 60,
  "llmRateLimitPerMin": 30,
  "maxToolCallsPerMessage": 20,

  "allowedDomains": [],
  "blockedDomains": [],

  "toolPermissions": {
    "shell": true,
    "fileRead": true,
    "fileWrite": true,
    "webFetch": true,
    "browser": true,
    "email": false,
    "socialMedia": false,
    "systemControl": false
  },

  "integrations": {
    "email": {
      "host": "", "port": 993, "secure": true,
      "user": "", "pass": "",
      "smtpHost": "", "smtpPort": 587
    },
    "github": { "token": "" },
    "mastodon": { "instanceUrl": "", "accessToken": "" },
    "reddit": {
      "clientId": "", "clientSecret": "",
      "username": "", "password": ""
    }
  }
}
```

### Tool Permissions

Each tool category can be independently enabled or disabled at runtime:

| Permission | Tools Affected | Default | Risk |
|---|---|---|---|
| `shell` | `run_shell` | ✅ ON | High |
| `fileRead` | `read_file`, `list_directory` | ✅ ON | Low |
| `fileWrite` | `write_file` | ✅ ON | Medium |
| `webFetch` | `web_fetch` | ✅ ON | Low |
| `browser` | `browser_action` | ✅ ON | Medium |
| `email` | `email_read`, `email_search`, `email_send` | ❌ OFF | High |
| `socialMedia` | GitHub, Mastodon, Reddit tools | ❌ OFF | High |
| `systemControl` | Clipboard, notifications, apps, screenshots | ❌ OFF | Critical |

### Domain Filtering

- **`allowedDomains`**: If non-empty, `web_fetch` and `browser_action` can only access these domains. Acts as a whitelist.
- **`blockedDomains`**: These domains are always blocked, even if `allowedDomains` is empty.

Example — only allow GitHub and your company wiki:
```json
{
  "allowedDomains": ["github.com", "api.github.com", "wiki.mycompany.com"],
  "blockedDomains": ["evil.com"]
}
```

### Dangerous Changes

The following settings are classified as **dangerous** and require a confirmation token when changed via the API or dashboard:

- Disabling `sandboxEnabled` (removes shell command filtering)
- Disabling `ssrfProtectionEnabled` (exposes internal networks)
- Disabling `gatewayAuthEnabled` (anyone on network can control agent)
- Enabling `allowLocalhost` (agent can reach local services)
- Setting `autonomyLevel` to `high` (full unsupervised execution)

When you toggle these in the admin dashboard, a modal appears requiring you to type `CONFIRM`. Via the API, you must first obtain a time-limited HMAC token from `POST /admin/api/settings/confirm`.

---

## Configuration Examples

### Minimal (CLI-only, Anthropic)

```env
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-api03-your-key-here
AGENT_NAME=TETSUOBOT
```

### Full Production Setup

```env
# LLM
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-api03-...
OPENAI_API_KEY=sk-proj-...
OLLAMA_MODEL=llama3.1

# Agent
AGENT_NAME=TETSUOBOT
AUTONOMY_LEVEL=medium
MAX_TOOL_CALLS=20
WORKSPACE_DIR=./workspace

# Channels
TELEGRAM_BOT_TOKEN=123456789:AAF...
TELEGRAM_ALLOWED_USERS=12345678
DISCORD_BOT_TOKEN=MTIz...
DISCORD_ALLOWED_USERS=987654321

# Heartbeat
HEARTBEAT_ENABLED=true
HEARTBEAT_INTERVAL=*/30 * * * *
HEARTBEAT_CHANNEL=telegram

# Security
SANDBOX_ENABLED=true
AUDIT_LOG_ENABLED=true

# Gateway
GATEWAY_HOST=127.0.0.1
GATEWAY_PORT=18789
```

### Fully Offline (Ollama Only)

```env
LLM_PROVIDER=ollama
OLLAMA_MODEL=llama3.1
OLLAMA_BASE_URL=http://127.0.0.1:11434
AGENT_NAME=TETSUOBOT
AUTONOMY_LEVEL=low
```

No API keys needed. All processing stays on your machine.
