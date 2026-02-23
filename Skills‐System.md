# Skills System

Skills are natural-language instruction files that extend TETSUOBOT's capabilities without writing code.

---

## How Skills Work

1. Skills are stored as `SKILL.md` files in `workspace/skills/`
2. On startup, TETSUOBOT parses all skill files and loads their instructions
3. Skill instructions are injected into the LLM system prompt
4. When the agent encounters a relevant task, it follows the skill's instructions

---

## SKILL.md Format

```markdown
---
name: daily-briefing
description: Generate a comprehensive daily briefing
version: "1.0"
author: TETSUOBOT
triggers:
  - morning
  - briefing
  - daily summary
---

# Daily Briefing Skill

When asked for a morning briefing or daily summary:

1. Check for unread emails (if email integration is enabled)
2. Check GitHub notifications and open PRs
3. Review today's calendar events (if calendar trigger is set up)
4. Check the task queue for pending or overdue items
5. Summarize weather if the user has mentioned their location

Format the briefing with clear sections and emoji headers:
- 📧 Email Summary
- 🐙 GitHub Activity
- 📅 Today's Schedule
- 📋 Pending Tasks

Keep it concise — no more than 3 bullet points per section.
```

### Frontmatter Fields

| Field | Required | Description |
|---|---|---|
| `name` | ✅ | Unique skill identifier |
| `description` | ✅ | Brief description of what the skill does |
| `version` | ❌ | Version string |
| `author` | ❌ | Who created the skill |
| `triggers` | ❌ | Keywords that activate the skill |
| `tools` | ❌ | Tools this skill uses (informational) |

### Instructions

The body of the skill file (after the frontmatter) contains natural-language instructions that are added to the agent's system prompt. Write them as you would instruct a colleague.

---

## Self-Extending Agent

TETSUOBOT can create its own skills using the `create_skill` tool:

```
> Create a skill for summarizing pull requests in detail

Agent calls: create_skill({
  name: "pr-summarizer",
  description: "Detailed pull request analysis and summary",
  instructions: "When asked to summarize a PR: 1. Fetch the PR diff... 2. Analyze...",
  triggers: "pr, pull request, code review"
})
→ Created skill: pr-summarizer (workspace/skills/pr-summarizer.md)
```

The new skill is available immediately without restarting.

---

## Included Example Skills

### `daily-briefing`
Generates a morning briefing from email, GitHub, calendar, and tasks.

### `code-assistant`
Enhanced coding instructions: read context, explain changes, suggest tests, follow project conventions.

---

## Managing Skills

### List Skills

```
> list_skills

Loaded skills:
  daily-briefing — Generate a comprehensive daily briefing
    Triggers: morning, briefing, daily summary
  code-assistant — Enhanced coding assistant
    Triggers: code, programming, debug, fix
```

### Manually Creating Skills

Create a `.md` file in `workspace/skills/` with the format above. It will be loaded on next startup.

### Disabling a Skill

Rename the file to remove the `.md` extension, or move it out of the skills directory.
