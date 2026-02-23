# Type Definitions

Key TypeScript interfaces used throughout TETSUOBOT. Full definitions in `src/types.ts`.

---

## Core Types

```typescript
type Id = string;                                    // UUID
type ChannelType = 'telegram' | 'discord' | 'webchat' | 'cli';
type AutonomyLevel = 'low' | 'medium' | 'high';
type LLMProvider = 'anthropic' | 'openai' | 'ollama';
```

---

## Messages

```typescript
interface InboundMessage {
  id: Id;
  channel: ChannelType;
  channelMessageId: string;
  userId: string;
  userName: string;
  text: string;
  attachments?: Attachment[];
  timestamp: Date;
}

interface OutboundMessage {
  channel: ChannelType;
  userId: string;
  text: string;
  attachments?: Attachment[];
  replyToMessageId?: string;
}
```

---

## Tasks

```typescript
type TaskStatus = 'pending' | 'running' | 'waiting_approval' 
                | 'paused' | 'completed' | 'failed' | 'cancelled';
type TaskPriority = 'low' | 'normal' | 'high' | 'critical';

interface Task {
  id: Id;
  parentId?: Id;
  title: string;
  description: string;
  status: TaskStatus;
  priority: TaskPriority;
  progress: number;           // 0-100
  steps: TaskStep[];
  result?: string;
  error?: string;
  source: { channel: ChannelType; userId: string };
  model?: string;
  provider?: LLMProvider;
  usage: { inputTokens: number; outputTokens: number; estimatedCost: number };
  scratchpad: string;
  tags: string[];
  createdAt: Date;
  startedAt?: Date;
  completedAt?: Date;
}
```

---

## Approvals

```typescript
interface ApprovalRequest {
  id: Id;
  taskId: Id;
  stepDescription: string;
  proposedAction: {
    tool: string;
    input: Record<string, unknown>;
    reasoning: string;
  };
  riskLevel: 'low' | 'medium' | 'high' | 'critical';
  riskExplanation: string;
  status: 'pending' | 'approved' | 'rejected' | 'expired';
  channel: ChannelType;
  userId: string;
  createdAt: Date;
  expiresAt: Date;
}
```

---

## Orchestration

```typescript
interface SubAgent {
  id: Id;
  name: string;
  role: string;              // "researcher", "coder", "writer", "reviewer"
  provider: LLMProvider;
  model: string;
  status: 'idle' | 'busy' | 'error' | 'stopped';
  currentTaskId?: Id;
  routingReason: string;
  usage: { inputTokens: number; outputTokens: number; estimatedCost: number };
}

interface PlannedSubtask {
  id: Id;
  title: string;
  description: string;
  role: string;
  modelTier: 'fast' | 'balanced' | 'reasoning' | 'local';
  parallelGroup?: string;
  complexity: number;        // 1-10
  requiresPrivacy: boolean;
  status: TaskStatus;
  assignedAgentId?: Id;
}

interface ModelRoute {
  tier: 'fast' | 'balanced' | 'reasoning' | 'local';
  provider: LLMProvider;
  model: string;
  maxTokens: number;
  costPer1kInput: number;
  costPer1kOutput: number;
}
```

---

## Triggers

```typescript
type TriggerType = 'file_watch' | 'webhook' | 'calendar' | 'cron' | 'email_watch';

interface TriggerDefinition {
  id: Id;
  type: TriggerType;
  name: string;
  enabled: boolean;
  config: Record<string, unknown>;
  action: {
    type: 'message' | 'task' | 'skill';
    content: string;
    channel?: ChannelType;
    userId?: string;
  };
  lastTriggered?: Date;
  triggerCount: number;
}
```

---

## Memory

```typescript
interface MemoryEntry {
  id: Id;
  type: 'conversation' | 'fact' | 'preference' | 'task' | 'note';
  content: string;
  tags: string[];
  source: { channel: ChannelType; userId: string };
  importance: number;        // 0-10
  createdAt: Date;
  updatedAt: Date;
}
```

---

## Events

```typescript
type AgentEvent =
  | { type: 'message_received'; message: InboundMessage }
  | { type: 'message_sent'; message: OutboundMessage }
  | { type: 'tool_called'; tool: string; input: Record<string, unknown> }
  | { type: 'tool_result'; tool: string; result: string; isError: boolean }
  | { type: 'heartbeat_tick'; tasks: HeartbeatTask[] }
  | { type: 'skill_loaded'; skill: SkillManifest }
  | { type: 'error'; error: string; context?: string }
  | { type: 'task_created'; task: Task }
  | { type: 'task_updated'; task: Task }
  | { type: 'task_completed'; task: Task }
  | { type: 'approval_requested'; approval: ApprovalRequest }
  | { type: 'approval_resolved'; approval: ApprovalRequest }
  | { type: 'subtask_spawned'; parentId: Id; subtask: PlannedSubtask; agentId: Id }
  | { type: 'trigger_fired'; trigger: TriggerDefinition; payload?: unknown };
```
