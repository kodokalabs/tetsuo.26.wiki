# Multi-Agent Orchestration

TETSUOBOT's orchestration system is what transforms a single chatbot into a team of AI workers. Complex tasks are automatically decomposed, routed to optimal models, executed in parallel, and synthesized into a cohesive result.

---

## How It Works

### The Pipeline

```
User Request
     │
     ▼
┌─────────────┐
│  Complexity  │──── Simple? ──► Execute directly in agent loop
│  Detection   │
└──────┬──────┘
       │ Complex
       ▼
┌─────────────┐
│   Planner   │  LLM call: "Decompose this into subtasks"
│             │  Output: subtasks with roles, tiers, parallel groups
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Router    │  For each subtask:
│             │  complexity + privacy → model tier → provider/model
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│         Parallel Execution           │
│                                      │
│  Group A (concurrent)                │
│  ┌─────────┐  ┌─────────┐          │
│  │ Agent 1  │  │ Agent 2  │          │
│  │ Haiku    │  │ Haiku    │          │
│  └────┬─────┘  └────┬─────┘          │
│       │              │               │
│  Group B (after A completes)         │
│  ┌─────────┐                         │
│  │ Agent 3  │                         │
│  │ Opus     │                         │
│  └────┬─────┘                         │
│       │                              │
│  Group C (after B completes)         │
│  ┌─────────┐                         │
│  │ Agent 4  │                         │
│  └────┬─────┘                         │
└───────┼──────────────────────────────┘
        │
        ▼
┌─────────────┐
│ Synthesizer │  Coordinator LLM call: combine all results
└──────┬──────┘
       │
       ▼
   Final Result
```

---

## Complexity Detection

TETSUOBOT auto-detects whether a task needs orchestration based on two heuristics:

1. **Word count** — descriptions over 100 words suggest multi-part work
2. **Complexity indicators** — pattern matching for phrases like:
   - "first... then..." (sequential steps)
   - "compare... with..." (comparison tasks)
   - "research... and write..." (multi-phase work)
   - "comprehensive", "multiple", "plan"
   - Multiple "and" conjunctions

If 2+ indicators match, or the description exceeds 100 words, orchestration activates.

You can also force it with the `orchestrate` parameter:

```
> Create a task to organize my downloads folder
  → Direct execution (simple)

> Research the top 5 competitors in the AI agent space, compare their features,
  analyze pricing, and write a comprehensive report with recommendations
  → Orchestrator activates (complex, multiple phases)
```

---

## The Planner

The planner is an LLM call that decomposes a task into subtasks. It receives:

- The task title and description
- The list of available tools
- Guidelines for decomposition

It returns a JSON structure:

```json
{
  "subtasks": [
    {
      "title": "Search competitor websites",
      "description": "Find and catalog the top 5 AI agent companies",
      "role": "researcher",
      "modelTier": "fast",
      "parallelGroup": "A",
      "complexity": 3,
      "requiresPrivacy": false
    },
    {
      "title": "Analyze pricing models",
      "description": "Compare pricing tiers across all competitors",
      "role": "researcher",
      "modelTier": "fast",
      "parallelGroup": "A",
      "complexity": 4,
      "requiresPrivacy": false
    },
    {
      "title": "Deep feature comparison",
      "description": "Detailed analysis of features, strengths, weaknesses",
      "role": "reviewer",
      "modelTier": "reasoning",
      "parallelGroup": "B",
      "complexity": 8,
      "requiresPrivacy": false
    },
    {
      "title": "Write final report",
      "description": "Synthesize findings into a structured report",
      "role": "writer",
      "modelTier": "balanced",
      "parallelGroup": "C",
      "complexity": 6,
      "requiresPrivacy": false
    }
  ]
}
```

### Subtask Properties

| Property | Description |
|---|---|
| `title` | Short name for the subtask |
| `description` | Detailed instructions |
| `role` | Agent specialization: `researcher`, `coder`, `writer`, `reviewer`, `executor` |
| `modelTier` | Suggested model tier: `fast`, `balanced`, `reasoning`, `local` |
| `parallelGroup` | Letter (A, B, C...). Same letter = run concurrently |
| `complexity` | 1-10 scale. Affects model routing |
| `requiresPrivacy` | If true, routes to local model (never leaves machine) |

---

## The Router

The model router maps each subtask to a concrete provider and model:

### Routing Rules

| Condition | Route |
|---|---|
| `requiresPrivacy: true` | → Ollama (local, zero-cost, data stays on machine) |
| `complexity: 1-3` | → Fast tier (Haiku, GPT-4o-mini) |
| `complexity: 4-7` | → Balanced tier (Sonnet, GPT-4o) |
| `complexity: 8-10` | → Reasoning tier (Opus) |
| Budget < $0.10 remaining | → Cheapest available tier |

### Default Model Tiers

| Tier | Provider | Model | Cost ($/1K tokens) |
|---|---|---|---|
| **fast** | Anthropic | claude-haiku-4-5 | $0.0008 in / $0.004 out |
| **balanced** | Anthropic | claude-sonnet-4-5 | $0.003 in / $0.015 out |
| **reasoning** | Anthropic | claude-opus-4-6 | $0.015 in / $0.075 out |
| **local** | Ollama | llama3.1 | $0 / $0 |

If you have multiple API keys configured, the router automatically detects available tiers. For example, with both Anthropic and OpenAI keys, you might see `fast → gpt-4o-mini` and `reasoning → claude-opus`.

---

## Parallel Execution

Subtasks in the same parallel group execute concurrently using `Promise.allSettled`:

```
Group A: [search-websites, analyze-pricing]  → Both start at once
Group B: [deep-comparison]                    → Waits for Group A
Group C: [write-report]                       → Waits for Group B
```

Each sub-agent:
1. Gets a dedicated child task in the task queue
2. Runs its own LLM call loop (up to 15 iterations)
3. Has access to all tools
4. Receives context from previously completed subtasks
5. Tracks its own token usage and cost
6. Requests approval for dangerous actions (respects autonomy level)

### Failure Handling

If a sub-agent fails:
- The failure is recorded but doesn't abort the entire plan
- Other sub-agents in the same group continue
- The synthesizer receives the error message and works with available results
- The parent task logs the failure in its scratchpad

---

## Result Synthesis

After all subtasks complete, a coordinator LLM call receives:
- The original task description
- Each subtask's title, role, model tier, and result (truncated to 5000 chars)
- Instructions to combine results into a cohesive response

The coordinator resolves conflicts between sub-agent outputs and produces the final answer.

---

## Monitoring Sub-Agents

### Via Chat

```
> /tasks
[running    ] [████████████░░░░░░░░] Research AI competitors [a1b2c3d4] $0.045

> Use the agent_status tool
🟢 researcher-a1b2c3 (researcher)
  Model: anthropic/claude-haiku-4-5-20251001
  Status: busy — working on a1b2c3d4
  Usage: 2,451 tokens, $0.0023
  Routing: Complexity:3, Tier:fast, Privacy:false

🟢 researcher-e5f6g7 (researcher)
  Model: anthropic/claude-haiku-4-5-20251001
  Status: busy — working on e5f6g7h8
  Usage: 1,823 tokens, $0.0017

=== Available Model Routes ===
  fast: anthropic/claude-haiku-4-5 — $0.0008/$0.004 per 1K tokens
  balanced: anthropic/claude-sonnet-4-5 — $0.003/$0.015 per 1K tokens
  reasoning: anthropic/claude-opus-4-6 — $0.015/$0.075 per 1K tokens
  local: ollama/llama3.1 — $0/$0 per 1K tokens
```

### Via Admin Dashboard

The **Agents** panel shows:
- All active sub-agents with name, role, model, status
- Per-agent token count and cost
- All available model routes with pricing

---

## Cost Implications

Multi-agent orchestration multiplies LLM calls. A single complex task might involve:
- 1 planning call (balanced model)
- 4-8 sub-agent loops (2-15 calls each, various models)
- 1 synthesis call (balanced model)

**Typical costs for a complex task:**
- Fast subtasks (Haiku): $0.001-0.01 each
- Balanced subtasks (Sonnet): $0.01-0.05 each
- Reasoning subtasks (Opus): $0.05-0.20 each
- Total for a 4-subtask plan: $0.05-0.30

Set daily budgets to prevent runaway costs. See [[Cost Tracking]].

---

## Privacy Routing

When a subtask is flagged as `requiresPrivacy: true`, the router sends it to the local Ollama model. This ensures:

- The data never leaves your machine
- No API calls are made
- Zero cost
- Complete privacy

Use this for tasks involving:
- Personal financial data
- Medical records
- Proprietary code
- Passwords or credentials
- Anything you wouldn't want sent to a cloud API

The planner automatically flags subtasks as privacy-sensitive when the task description mentions personal, confidential, or sensitive data. You can also set `requiresPrivacy` manually when creating tasks via the API.
