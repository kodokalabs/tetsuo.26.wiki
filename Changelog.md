# Changelog

## v0.2.0 — Multi-Agent Orchestration Release

**New Modules:**
- **Multi-Agent Orchestrator** — task decomposition, model routing, parallel sub-agent execution, result synthesis
- **Model Router** — complexity/privacy-based routing across fast/balanced/reasoning/local tiers
- **Persistent Task Queue** — crash-recoverable task state machine with priority ordering
- **Approval Workflow** — risk-classified pending actions with chat commands and dashboard approval
- **Cost Tracker** — per-call token counting, per-model breakdowns, configurable budgets with hard stops
- **Event Triggers** — file watch, webhooks, cron schedules, calendar polling, email watch

**New Tools (9):**
- `create_task`, `task_status`, `task_action` — task management
- `check_approvals`, `resolve_approval` — approval workflow
- `agent_status` — sub-agent monitoring
- `cost_report`, `set_budget` — cost management
- `create_trigger`, `list_triggers`, `delete_trigger` — trigger management

**Updated:**
- **LLM Provider** — per-call provider/model override for sub-agents
- **Agent Loop** — chat commands, budget checks, trigger processing
- **Admin Dashboard** — expanded from 4 to 8 panels (tasks, agents, costs, triggers)
- **Types** — 12 new interfaces (Task, Approval, SubAgent, Trigger, etc.)
- **Index** — full initialization chain for all new modules

**Stats:** 26 files, ~6900 lines

---

## v0.1.0 — Initial Release

**Core Features:**
- Agent loop with multi-model LLM support (Anthropic, OpenAI, Ollama)
- 13 built-in tools (shell, files, web, browser, memory, scheduling, skills)
- Telegram, Discord, CLI, WebSocket chat channels
- Markdown-based memory with auto-summarization
- SKILL.md skill system (self-extending)
- Heartbeat system for proactive behavior
- Email tools (IMAP/SMTP)
- Social media tools (GitHub, Mastodon, Reddit)
- System control tools (clipboard, notifications, apps, screenshots)
- Security hardening (sandbox, SSRF, shell filter, auth, audit)
- Admin dashboard (4 panels)
- Setup wizards (PowerShell + bash)

**Stats:** 19 files, ~4400 lines
