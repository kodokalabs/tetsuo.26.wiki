# TETSUOBOT — Documentation Wiki

<p align="center">
  <strong>A local-first autonomous AI agent with multi-agent orchestration, persistent task management, reactive event triggers, and a full web admin dashboard.</strong>
</p>

<p align="center">
  <code>26 source files</code> · <code>~6900 lines TypeScript</code> · <code>30+ tools</code> · <code>8-panel admin UI</code>
</p>

---

## What is TETSUOBOT?

TETSUOBOT is an autonomous AI agent that runs locally on your machine. Unlike cloud-hosted assistants, TETSUOBOT has direct access to your operating system, files, shell, browser, email, and social accounts — controlled by configurable security boundaries and an approval workflow that keeps you in the loop.

TETSUOBOT doesn't just answer questions. It executes real tasks: writes code, manages files, sends emails, posts to social media, monitors your inbox, reacts to file changes, and can decompose complex multi-step projects across multiple AI models running in parallel.

### Key Differentiators

- **Runs locally** — your data stays on your machine. Private tasks can be routed to a local Ollama model that never touches the internet.
- **Multi-agent orchestration** — complex tasks are automatically decomposed into subtasks and distributed across different AI models (fast, balanced, reasoning, local) running concurrently.
- **Persistent task queue** — tasks survive restarts, track progress, and have a full state machine with crash recovery.
- **Approval workflow** — the agent proposes actions and waits for your go-ahead before doing anything risky. Approve via chat or the web dashboard.
- **Event triggers** — file watchers, webhooks, cron schedules, calendar events, and email filters make the agent reactive, not just conversational.
- **Cost tracking** — per-call token counting, per-model breakdowns, configurable daily budgets with optional hard stops.
- **30+ tools** — from sandboxed shell commands to headless browser automation, email, GitHub, Mastodon, Reddit, OS control, and more.
- **Security-first** — every dangerous capability is off by default and requires explicit double-confirmation to enable.

---

## Quick Navigation

### Getting Started
- [[Installation]] — Prerequisites, setup wizard, first run
- [[Configuration]] — Environment variables, runtime settings, two-tier config system
- [[Quick Start Guide]] — Your first conversation, first task, first trigger

### Core Concepts
- [[Architecture]] — System design, module map, data flow
- [[Agent Loop]] — How messages are processed, tool execution cycle
- [[Multi-Agent Orchestration]] — Task decomposition, model routing, parallel execution
- [[Task Queue]] — Persistent tasks, state machine, crash recovery
- [[Approval Workflow]] — Risk classification, chat commands, auto-expiry

### Features
- [[Tools Reference]] — All 30+ tools with parameters and examples
- [[Event Triggers]] — File watch, webhooks, cron, calendar, email polling
- [[Cost Tracking]] — Token counting, budgets, model-level breakdowns
- [[Memory System]] — Conversations, long-term facts, keyword search
- [[Skills System]] — SKILL.md format, self-extending agent
- [[Chat Channels]] — Telegram, Discord, CLI, WebSocket
- [[Chat Commands]] — /approve, /reject, /pending, /tasks, /cost, /status

### Administration
- [[Admin Dashboard]] — 8-panel web UI walkthrough
- [[Security]] — Sandbox, SSRF, shell hardening, auth, audit logging
- [[Integrations]] — Email, GitHub, Mastodon, Reddit setup guides

### Reference
- [[API Reference]] — Gateway HTTP + WebSocket endpoints
- [[Type Definitions]] — All TypeScript interfaces
- [[Project Structure]] — File tree with module descriptions
- [[Troubleshooting]] — Common issues, error messages, debugging
- [[FAQ]] — Frequently asked questions
- [[Changelog]] — Version history

---

## System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| Node.js | v20.0.0 | v22+ LTS |
| OS | Windows 10, macOS 12, Ubuntu 22 | Windows 11, macOS 14, Ubuntu 24 |
| RAM | 2 GB free | 4 GB+ |
| Disk | 200 MB | 1 GB (for browser + workspace) |
| LLM | Any one provider configured | Anthropic + Ollama (for multi-agent) |

## License

MIT — see [LICENSE](LICENSE) for details.
