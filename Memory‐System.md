# Memory System

TETSUOBOT has a local-first memory system that stores conversations and long-term facts as human-readable files.

---

## Memory Types

### Conversation Threads

Stored in `workspace/memory/conversations/` as JSON files, one per user per channel.

**Filename format:** `{channel}-{userId}.json`

Each thread contains:
- Message history (user + assistant + tool calls)
- Creation and update timestamps
- Optional summary (generated when thread exceeds 100 messages)

### Long-term Facts

Stored in `workspace/memory/facts/` as Markdown files with YAML frontmatter.

**Example:**
```markdown
---
id: a1b2c3d4-...
type: preference
tags: [coding, languages]
importance: 7
source:
  channel: telegram
  userId: "12345678"
createdAt: 2026-02-20T10:00:00Z
updatedAt: 2026-02-20T10:00:00Z
---
User prefers TypeScript over JavaScript and uses ESM modules.
```

### Memory Types

| Type | Purpose | Example |
|---|---|---|
| `fact` | Factual information about the user or world | "User's name is Alex" |
| `preference` | User preferences and habits | "Prefers dark mode and vim keybindings" |
| `task` | Task-related notes and outcomes | "Deployed v2.0 to production on Feb 20" |
| `note` | General notes | "Meeting with Sarah moved to Thursday" |

---

## Using Memory

### Storing Memories

The agent automatically decides when to store memories. You can also explicitly ask:

```
> Remember that my preferred programming language is Rust
Agent calls: remember({
  content: "User's preferred programming language is Rust",
  type: "preference",
  tags: "coding, languages",
  importance: 7
})
→ Remembered.
```

### Recalling Memories

```
> What programming language do I prefer?
Agent calls: recall({ query: "programming language preference" })
→ Returns matching memories ranked by relevance and importance
```

### How Search Works

The `recall` tool uses keyword-based search with importance-weighted scoring:
1. Query is tokenized into keywords
2. Each memory is scored by keyword matches in content and tags
3. Importance score (0-10) acts as a multiplier
4. Results sorted by combined score

---

## Conversation Summarization

When a conversation thread exceeds 100 messages, it is automatically summarized:
1. The oldest messages are sent to the LLM for summarization
2. The summary replaces the old messages
3. Recent messages are preserved in full

This keeps the context window manageable while preserving important context.

---

## Storage Format

Everything is stored as plain files — no database required:
- Human-readable and editable
- Greppable with standard tools
- Git-backupable
- Portable between machines

```
workspace/memory/
├── conversations/
│   ├── telegram-12345678.json
│   ├── discord-987654321.json
│   └── cli-cli-user.json
└── facts/
    ├── a1b2c3d4.md
    ├── e5f6g7h8.md
    └── ...
```
