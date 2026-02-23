# Quick Start Guide

This guide takes you from zero to a working TETSUOBOT in 5 minutes, then walks through your first conversation, task, and trigger.

---

## 1. Install and Run

```bash
git clone https://github.com/YOUR_USERNAME/tetsuobot.git
cd tetsuobot
./setup.sh        # or setup.bat on Windows
npm run dev
```

The setup wizard will ask for your LLM provider and API key. Everything else has sensible defaults.

---

## 2. Your First Conversation

Once the CLI prompt appears:

```
TETSUOBOT > What can you do?
```

TETSUOBOT will list its capabilities. Try some simple tasks:

```
TETSUOBOT > What files are in the workspace?
TETSUOBOT > Create a file called hello.txt with "Hello, World!" in it
TETSUOBOT > Read hello.txt back to me
TETSUOBOT > Remember that my name is Alex and I like Rust
```

---

## 3. Your First Complex Task

Ask for something that requires multiple steps:

```
TETSUOBOT > Research the top 3 TypeScript testing frameworks,
            compare their features, and write a recommendation
            to a file called testing-report.md
```

TETSUOBOT detects this is complex and activates the orchestrator:
- Creates subtasks for research, comparison, and writing
- Routes each to the appropriate model
- Runs research subtasks in parallel
- Synthesizes results into a report

Watch progress:
```
TETSUOBOT > /tasks
```

---

## 4. Your First Trigger

Set up a file watcher:

```
TETSUOBOT > Create a trigger that watches the workspace for new
            .md files and sends me a summary notification
```

Now create a new file:
```
TETSUOBOT > Write a file called notes.md with some project ideas
```

The file watcher fires, and TETSUOBOT notifies you about the new file.

---

## 5. Your First Memory

```
TETSUOBOT > Remember that my project uses PostgreSQL and deploys to AWS
```

Later (even in a different session):
```
TETSUOBOT > What database do I use?
```

TETSUOBOT recalls the stored memory.

---

## 6. Open the Dashboard

1. Open `http://127.0.0.1:18789/admin`
2. Enter the gateway token from `workspace/.gateway-token`
3. Explore the 8 panels: Security, Tools, Integrations, Tasks, Agents, Costs, Triggers, Audit

---

## Next Steps

- [[Configuration]] — customize all settings
- [[Integrations]] — set up email, GitHub, Mastodon, Reddit
- [[Event Triggers]] — automate reactions to events
- [[Multi-Agent Orchestration]] — understand how complex tasks work
- [[Security]] — review and harden security settings
