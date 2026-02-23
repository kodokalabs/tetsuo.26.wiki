# Chat Channels

TETSUOBOT supports multiple simultaneous chat channels through a common adapter interface.

---

## Supported Channels

| Channel | Library | Features |
|---|---|---|
| **CLI** | Built-in readline | Always available, colored output, interactive |
| **Telegram** | telegraf | Text + photos, 4096-char message splitting, user ID restriction |
| **Discord** | discord.js | DMs and channel filtering, user ID restriction |
| **WebSocket** | ws | Programmatic access, real-time events |

---

## CLI

The CLI is always available and starts automatically. No configuration needed.

### Commands

| Command | Action |
|---|---|
| `/approve <id>` | Approve a pending action |
| `/reject <id>` | Reject a pending action |
| `/pending` | List pending approvals |
| `/tasks` | List all tasks |
| `/cost` | Today's spending |
| `/status` | Agent info and uptime |
| `/quit` | Shut down TETSUOBOT |

---

## Telegram

### Setup

1. Message [@BotFather](https://t.me/BotFather) on Telegram
2. Create a new bot with `/newbot`
3. Copy the bot token
4. Get your user ID (message [@userinfobot](https://t.me/userinfobot))
5. Set `TELEGRAM_BOT_TOKEN` and `TELEGRAM_ALLOWED_USERS` in `.env`

### Features

- Supports text and photo messages
- Long messages auto-split at 4096 characters
- User ID restriction (only allowed users can interact)
- Chat commands work inline (`/approve`, `/reject`, etc.)

---

## Discord

### Setup

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications)
2. Create a new application → Bot → Reset Token → Copy token
3. Enable Message Content Intent under Bot → Privileged Gateway Intents
4. Invite the bot to your server with the OAuth2 URL generator (scopes: `bot`, permissions: `Send Messages`, `Read Message History`)
5. Set `DISCORD_BOT_TOKEN` and `DISCORD_ALLOWED_USERS` in `.env`

### Features

- Supports DMs and server channels
- User ID restriction
- Responds to direct messages and mentions

---

## WebSocket

The gateway provides a WebSocket endpoint at `ws://127.0.0.1:18789` for programmatic access.

### Connection

```javascript
const ws = new WebSocket('ws://127.0.0.1:18789');
ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'auth',
    token: 'YOUR_GATEWAY_TOKEN'
  }));
};
```

### Events

The WebSocket broadcasts sanitized agent events (tool calls, results, messages) in real time.

---

## Adding Custom Channels

Implement the `ChannelAdapter` interface:

```typescript
interface ChannelAdapter {
  type: ChannelType;
  start(): Promise<void>;
  stop(): Promise<void>;
  send(message: OutboundMessage): Promise<void>;
}
```

Register your adapter in `index.ts`:
```typescript
const myAdapter = createMyAdapter();
registerChannel(myAdapter);
await myAdapter.start();
```

All channels share the same agent loop, memory, and tools.
