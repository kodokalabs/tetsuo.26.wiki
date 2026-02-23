# Agent Loop

The agent loop is TETSUOBOT's core execution engine. It processes messages through a cycle of LLM calls and tool executions.

---

## Processing Flow

```
processMessage(message)
     │
     ├── 1. Chat Command Check
     │   Is it /approve, /reject, /pending, /tasks, /cost?
     │   If yes → handle immediately, return (no LLM call)
     │
     ├── 2. Budget Check
     │   canMakeCall() → if budget exceeded, return error message
     │
     ├── 3. Load Context
     │   ├── Load conversation thread from memory
     │   ├── Build system prompt:
     │   │   ├── Agent identity and autonomy rules
     │   │   ├── Current date/time
     │   │   ├── Available capabilities
     │   │   ├── Long-term memories (top 20)
     │   │   ├── Loaded skills
     │   │   ├── Today's cost summary
     │   │   └── Chat command reference
     │   └── Add user message to thread
     │
     ├── 4. Agent Loop (up to maxToolCalls iterations)
     │   │
     │   ├── Call LLM with messages + tools + system prompt
     │   │   (tracks tokens and cost)
     │   │
     │   ├── If no tool calls → save thread, return response
     │   │
     │   ├── If tool calls:
     │   │   ├── Add assistant message with tool_use blocks
     │   │   ├── Execute all tool calls (parallel)
     │   │   ├── Add tool results to thread
     │   │   └── Continue loop (LLM sees results, decides next step)
     │   │
     │   └── If max iterations reached → return partial result
     │
     └── 5. Save thread to memory
```

---

## System Prompt

The system prompt is rebuilt for every message and includes:

- **Agent identity:** name, autonomy level, workspace path
- **Autonomy rules:** what the agent can/cannot do without asking
- **Available capabilities:** tool categories with current permission status
- **Multi-agent instructions:** when and how to use orchestration
- **Approval reference:** chat commands for approve/reject
- **Cost awareness:** today's spend summary
- **Long-term memories:** the 20 most relevant memories
- **Skills:** instructions from all loaded SKILL.md files

This context-rich prompt is what makes TETSUOBOT feel like it knows you and your setup.

---

## Tool Execution

When the LLM returns tool calls:

1. Tool calls are extracted from the LLM response
2. Each call passes through the security guard:
   - Permission check (is this tool category enabled?)
   - Input validation (path sandboxing, SSRF check, shell filter)
   - Audit logging
3. If blocked, an error message is returned to the LLM
4. If allowed, the tool executes and returns results
5. Results are added to the conversation thread
6. The LLM is called again to process results

This loop continues until the LLM responds without tool calls (meaning it's done) or the maximum iteration count is reached.

---

## Heartbeat Processing

The heartbeat is a simplified agent loop:

1. Load HEARTBEAT.md checklist
2. Build system prompt
3. Send checklist to LLM: "Review these tasks. Act if needed. If nothing to do, respond HEARTBEAT_OK."
4. If `HEARTBEAT_OK`, silently return
5. Otherwise, the response is sent to the configured channel

---

## Trigger Processing

When an event trigger fires:

1. Build system prompt
2. Include trigger name, type, action description, and payload
3. LLM decides what to do based on the trigger context
4. Response is sent to the configured channel
