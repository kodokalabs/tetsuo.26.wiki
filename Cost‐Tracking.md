# Cost Tracking

TETSUOBOT tracks every LLM API call with token counts, model-specific pricing, and configurable budget limits.

---

## What Gets Tracked

Every LLM call records:
- **Model name** — which model was used (Haiku, Sonnet, Opus, GPT-4o, etc.)
- **Input tokens** — tokens sent to the API
- **Output tokens** — tokens received from the API
- **Estimated cost** — calculated from model-specific pricing
- **Timestamp** — when the call was made

Tracking happens automatically for direct agent loop calls, sub-agent calls during orchestration, heartbeat processing, and trigger processing.

---

## Viewing Costs

### Chat Command

```
> /cost
Today: 47 calls, 28,391 tokens, $0.1823
```

### Cost Report Tool

```
> Show me a detailed cost report for the last 7 days

=== Cost Report (last 7 days) ===
Daily budget: $5.00 | Hard stop: no

2026-02-23: 47 calls, 28,391 tokens, $0.1823
  claude-haiku-4-5: 31 calls, $0.0234
  claude-sonnet-4-5: 14 calls, $0.1201
  claude-opus-4-6: 2 calls, $0.0388
2026-02-22: 62 calls, 41,023 tokens, $0.2567

Total: $1.2341 over 7 days
Average: $0.1763/day
```

### Admin Dashboard

The **Costs** panel shows big-number summary (spend, calls, tokens, budget), budget settings form, and a 14-day usage history table.

---

## Budget Configuration

### Via Dashboard

Navigate to **Costs** → **Budget Settings**: set daily limit, weekly limit, and hard stop toggle.

### Via Chat

```
> Set my daily budget to $5 with a hard stop
Agent calls: set_budget({ dailyBudget: 5, hardStop: true })
→ Budget set: $5.00/day, $0.00/week, hard stop: true
```

### Budget Behavior

| Threshold | What Happens |
|---|---|
| **< 80%** used | Normal operation |
| **80-99%** used | Warning logged, agent mentions budget status |
| **≥ 100%** (hard stop OFF) | Warning only, calls continue |
| **≥ 100%** (hard stop ON) | **All LLM calls blocked.** Agent responds with budget exceeded message. |

---

## Per-Model Pricing Defaults

| Model | Input ($/1K) | Output ($/1K) |
|---|---|---|
| claude-haiku-4-5 | $0.0008 | $0.004 |
| claude-sonnet-4-5 | $0.003 | $0.015 |
| claude-opus-4-6 | $0.015 | $0.075 |
| gpt-4o-mini | $0.00015 | $0.0006 |
| gpt-4o | $0.005 | $0.015 |
| Ollama (any) | $0.000 | $0.000 |

---

## Storage

- **Daily usage:** `workspace/costs.json` (last 90 days)
- **Budget config:** `workspace/cost-config.json`
