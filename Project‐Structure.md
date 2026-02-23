# Project Structure

```
tetsuobot/
├── package.json                 Dependencies and scripts
├── tsconfig.json                TypeScript config (ESM, strict)
├── .env                         Bootstrap config (API keys, tokens)
├── .env.example                 Template for .env
├── setup.ps1                    Windows setup wizard (PowerShell)
├── setup.sh                     Unix/macOS setup wizard (bash)
├── setup.bat                    Windows double-click launcher
│
├── src/
│   ├── index.ts                 ★ Entry point — initializes everything
│   ├── types.ts                 ★ All TypeScript interfaces (50+)
│   ├── config.ts                Reads .env, exports typed configs
│   ├── events.ts                Typed pub/sub event bus
│   │
│   ├── security/
│   │   ├── guard.ts             Auth, SSRF, sandbox, shell filter, audit
│   │   └── settings.ts          Runtime settings manager (settings.json)
│   │
│   ├── admin/
│   │   └── dashboard.ts         Self-contained HTML admin UI + REST APIs
│   │
│   ├── orchestrator/
│   │   ├── planner.ts           Task decomposition + parallel execution
│   │   └── router.ts            Complexity/privacy → model routing
│   │
│   ├── tasks/
│   │   ├── queue.ts             Persistent task state machine
│   │   ├── approvals.ts         Approval workflow (approve/reject)
│   │   └── costs.ts             Token counting + budget management
│   │
│   ├── triggers/
│   │   └── engine.ts            File watch, webhook, cron, calendar, email
│   │
│   ├── gateway/
│   │   ├── server.ts            Express HTTP + WebSocket server
│   │   └── agent.ts             Core agent loop + chat commands
│   │
│   ├── tools/
│   │   ├── registry.ts          Tool registration + core tools
│   │   ├── tasks.ts             Task queue + orchestration tools
│   │   ├── system.ts            OS control (clipboard, apps, etc.)
│   │   ├── email.ts             IMAP/SMTP email tools
│   │   └── social.ts            GitHub, Mastodon, Reddit
│   │
│   ├── llm/
│   │   └── provider.ts          Anthropic, OpenAI, Ollama (per-call override)
│   │
│   ├── channels/
│   │   └── adapters.ts          Telegram, Discord, CLI, WebSocket
│   │
│   ├── memory/
│   │   └── store.ts             Conversations + long-term facts
│   │
│   ├── skills/
│   │   └── loader.ts            SKILL.md parser and loader
│   │
│   ├── heartbeat/
│   │   └── scheduler.ts         Cron-based proactive behavior
│   │
│   └── utils/
│       └── logger.ts            Colored, module-tagged logger
│
├── workspace/                   Runtime data (auto-created)
│   ├── .gateway-token           Auth token
│   ├── settings.json            Runtime settings
│   ├── triggers.json            Trigger definitions
│   ├── costs.json               Usage history
│   ├── cost-config.json         Budget settings
│   ├── HEARTBEAT.md             Heartbeat checklist
│   ├── memory/
│   │   ├── conversations/       Thread JSON files
│   │   └── facts/               Memory Markdown files
│   ├── tasks/                   Task JSON files
│   ├── approvals/               Approval JSON files
│   ├── skills/                  SKILL.md files
│   └── logs/
│       └── audit-YYYY-MM-DD.jsonl
│
└── dist/                        Compiled JavaScript (npm run build)
```

---

## Stats

| Metric | Value |
|---|---|
| Source files | 26 |
| Total lines | ~6,900 |
| Dependencies | 14 runtime + 6 dev |
| Tools | 30+ |
| Event types | 16 |
| Type interfaces | 50+ |
