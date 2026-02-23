# Installation

This guide covers every step from a fresh machine to a running TETSUOBOT instance.

---

## Prerequisites

### Required

| Dependency | Version | Purpose |
|---|---|---|
| **Node.js** | v20.0.0+ | Runtime for the agent |
| **npm** | v9+ (ships with Node) | Package management |
| **Git** | Any recent version | Clone the repository |

### Optional (for specific features)

| Dependency | Purpose | Install |
|---|---|---|
| **Chromium / Chrome** | Headless browser automation (`browser_action` tool) | Puppeteer downloads automatically |
| **xclip / xsel** | Linux clipboard tools (`clipboard_read/write`) | `sudo apt install xclip` |
| **notify-send** | Linux desktop notifications | `sudo apt install libnotify-bin` |
| **Ollama** | Local LLM inference (free, private) | [ollama.com](https://ollama.com) |

### Checking Prerequisites

```bash
node --version   # Should print v20.x.x or higher
npm --version    # Should print 9.x or higher
git --version    # Any version
```

If Node.js is missing:

**Windows:**
```powershell
winget install OpenJS.NodeJS.LTS
```

**macOS:**
```bash
brew install node@22
```

**Ubuntu/Debian:**
```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install nodejs
```

---

## Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/tetsuobot.git
cd tetsuobot
```

---

## Setup Wizard (Recommended)

The setup wizard is a guided, interactive installer that walks you through every configuration option with security explanations and double-confirmation for dangerous settings.

### Windows

Double-click `setup.bat`, or run from PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File setup.ps1
```

### macOS / Linux

```bash
chmod +x setup.sh
./setup.sh
```

### Cross-platform (npm)

```bash
npm run setup
```

### What the Wizard Does (10 Steps)

| Step | What it configures |
|---|---|
| 1. Prerequisites | Verifies Node.js v20+, npm, git |
| 2. Dependencies | Runs `npm install` |
| 3. Agent Identity | Sets the agent's display name |
| 4. LLM Provider | Anthropic / OpenAI / Ollama — API key, model selection |
| 5. Chat Channels | Telegram bot token, Discord bot token, user ID restrictions |
| 6. Autonomy Level | Low / Medium / High with danger warnings |
| 7. Heartbeat | Enable proactive behavior, set interval |
| 8. Integrations | Email, GitHub, Mastodon, Reddit, System Control |
| 9. Security | Review and optionally customize all protections |
| 10. Generate | Creates `.env`, `settings.json`, workspace directories, builds TypeScript |

Every dangerous option (high autonomy, email access, system control, disabling security) triggers a **double-confirmation prompt** — you must type `YES` then `CONFIRM`.

The wizard creates two config files:
- `.env` — static bootstrap config (API keys, provider). File-permission-locked to your user.
- `workspace/settings.json` — runtime-mutable settings (modifiable via admin dashboard without restart).

---

## Manual Installation

If you prefer to configure everything by hand:

### 1. Install Dependencies

```bash
npm install
```

### 2. Create `.env`

```bash
cp .env.example .env
```

Edit `.env` with your preferred editor. At minimum, you need an LLM provider:

```env
# Required: at least one LLM provider
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Agent identity
AGENT_NAME=TETSUOBOT
AUTONOMY_LEVEL=medium

# Optional: Telegram
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
TELEGRAM_ALLOWED_USERS=your_telegram_user_id

# Optional: Discord
DISCORD_BOT_TOKEN=MTIz...
DISCORD_ALLOWED_USERS=your_discord_user_id
```

See [[Configuration]] for the full list of environment variables.

### 3. Build

```bash
npm run build
```

### 4. Create Workspace

The workspace is created automatically on first run, but you can pre-create it:

```bash
mkdir -p workspace/{skills,memory,tasks,approvals,logs}
```

---

## Running TETSUOBOT

### Production

```bash
npm start
```

### Development (hot reload)

```bash
npm run dev
```

### What Happens on Startup

1. Banner prints with provider, model, and autonomy level
2. Workspace directories are created if missing
3. Security audit log initializes
4. Runtime settings load from `workspace/settings.json`
5. Task queue loads (interrupted tasks auto-pause)
6. Approval queue loads (expired approvals auto-expire)
7. Cost tracker loads today's usage
8. Model router initializes available routes
9. Event triggers start (file watchers, cron jobs, etc.)
10. Skills load from `workspace/skills/`
11. Chat channels start (Telegram, Discord)
12. Heartbeat scheduler starts
13. Gateway HTTP server starts on port 18789
14. CLI interactive prompt appears

You'll see output like:

```
  ╔══════════════════════════════════════════╗
  ║                                          ║
  ║   🤖  TETSUOBOT                          ║
  ║   Autonomous Agent v0.2.0                ║
  ║                                          ║
  ║   Provider:  anthropic                   ║
  ║   Model:     claude-sonnet-4-5-20250929  ║
  ║   Autonomy:  medium                      ║
  ║                                          ║
  ╚══════════════════════════════════════════╝

[INFO] Admin: http://127.0.0.1:18789/admin
[INFO] Token: workspace/.gateway-token
[INFO] Chat commands: /approve, /reject, /pending, /tasks, /cost, /status, /quit

TETSUOBOT >
```

---

## Verifying Installation

Once running, try these in the CLI:

```
TETSUOBOT > Hello, what tools do you have?
```

The agent should list its available tools.

```
TETSUOBOT > /status
```

Should print agent info and uptime.

Open `http://127.0.0.1:18789/admin` in your browser to access the admin dashboard. You'll need the gateway token from `workspace/.gateway-token`.

---

## Updating

```bash
git pull origin main
npm install
npm run build
npm start
```

Runtime settings (`workspace/settings.json`) are preserved across updates. New default settings are merged automatically.

---

## Uninstalling

```bash
# Remove the project
rm -rf tetsuobot/

# Or keep workspace data
rm -rf tetsuobot/node_modules tetsuobot/dist
```

Your workspace data (memories, tasks, skills) lives in the `workspace/` directory. Back it up before removing if you want to preserve it.
