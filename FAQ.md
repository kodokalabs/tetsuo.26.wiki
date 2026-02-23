# FAQ

Frequently asked questions about TETSUOBOT.

---

### Is my data sent to the cloud?

It depends on your LLM provider. If you use Anthropic or OpenAI, your messages are sent to their APIs for processing. If you use Ollama, everything stays local. TETSUOBOT itself does not phone home or send telemetry.

For sensitive tasks, configure the model router to use Ollama (local) for privacy-flagged subtasks. See [[Multi-Agent Orchestration]] → Privacy Routing.

---

### Can I use TETSUOBOT without any API keys?

Yes — use Ollama as your LLM provider. Install Ollama, pull a model (`ollama pull llama3.1`), and set `LLM_PROVIDER=ollama` in your `.env`. No API keys needed, completely free.

---

### How much does it cost to run?

Depends on usage. Typical daily costs with Anthropic:
- Light use (10-20 messages): $0.05-0.15
- Medium use (50-100 messages): $0.20-0.80
- Heavy use with orchestration: $1-5

Set a daily budget to cap costs. See [[Cost Tracking]].

---

### Can multiple people use the same TETSUOBOT?

Yes, but with caveats. Multiple users can message the bot on Telegram/Discord simultaneously. Each user gets their own conversation thread and memory. However, they share the same workspace, tools, and settings. There's no per-user permission system — anyone in `ALLOWED_USERS` has full access.

---

### How do I add a new tool?

Register it in a TypeScript file:

```typescript
import { registerTool } from '../tools/registry.js';

registerTool(
  {
    name: 'my_tool',
    description: 'What this tool does',
    parameters: {
      type: 'object',
      properties: {
        input: { type: 'string', description: 'The input' }
      },
      required: ['input']
    }
  },
  async (input) => {
    // Your tool logic here
    return `Result: ${input.input}`;
  }
);
```

Import the file in `index.ts` and the tool is immediately available.

---

### Can TETSUOBOT use multiple LLM providers at once?

Yes — this is the multi-agent orchestration feature. Configure multiple API keys in `.env`, and the model router will assign different subtasks to different providers based on complexity and cost. See [[Multi-Agent Orchestration]].

---

### What happens if TETSUOBOT crashes mid-task?

Tasks are persisted to disk after every state change. On restart, interrupted tasks are automatically marked as "paused" and can be resumed. At most one step of work is lost.

---

### Can I run TETSUOBOT on a server?

Yes, but be careful with security:
1. Bind to `127.0.0.1` (not `0.0.0.0`)
2. Use a reverse proxy (nginx/caddy) with HTTPS for external access
3. Keep all security settings enabled
4. Set strong `ALLOWED_USERS` restrictions

---

### How do I back up TETSUOBOT's state?

Back up the `workspace/` directory. It contains all memories, tasks, skills, settings, and audit logs as plain files. You can use git:

```bash
cd workspace
git init
git add -A
git commit -m "backup"
```

---

### Can I use TETSUOBOT with Claude Code or other tools?

TETSUOBOT is a standalone agent. It doesn't integrate directly with Claude Code, but you can:
- Use the webhook trigger to receive events from other tools
- Use the REST API to send commands programmatically
- Share the workspace directory between tools

---

### Is there a way to reset everything?

Delete the workspace directory and restart:
```bash
rm -rf workspace/
npm start
```

This clears all memories, tasks, settings, and logs. A fresh workspace will be created on startup.
