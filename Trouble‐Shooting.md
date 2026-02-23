# Troubleshooting

Common issues and their solutions.

---

## Installation Issues

### `npm install` fails with permission errors

**Linux/macOS:** Don't use `sudo npm install`. Fix npm permissions:
```bash
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
```

**Windows:** Run PowerShell as Administrator.

### `setup.ps1` won't run on Windows

PowerShell execution policy may block scripts:
```powershell
powershell -ExecutionPolicy Bypass -File setup.ps1
```

### Node.js version too old

TETSUOBOT requires Node.js v20+. Check with `node --version`.

---

## Startup Issues

### "Fatal error: Cannot find module"

Run `npm run build` after any code changes. If using `npm run dev`, tsx handles this automatically.

### "ANTHROPIC_API_KEY not set"

Create a `.env` file in the project root (not the workspace). See [[Configuration]].

### Gateway fails to start on port 18789

Another process is using the port. Change it:
```env
GATEWAY_PORT=18790
```

Or find and kill the conflicting process:
```bash
lsof -i :18789    # macOS/Linux
netstat -ano | findstr 18789  # Windows
```

---

## Runtime Issues

### "Daily LLM budget exceeded"

Your configured budget limit has been hit. Options:
1. Increase the budget: dashboard → Costs → Budget Settings
2. Wait until tomorrow (resets at midnight)
3. Set `hardStop: false` to allow calls over budget (with warning)

### Agent not responding on Telegram/Discord

1. Check the bot token is correct
2. Verify `TELEGRAM_ALLOWED_USERS` / `DISCORD_ALLOWED_USERS` includes your user ID
3. For Telegram: make sure you've started a conversation with the bot (`/start`)
4. For Discord: enable Message Content Intent in the developer portal

### Tool calls failing with "permission denied"

The tool category is disabled. Enable it in the dashboard → Tools panel, or update `settings.json`:
```json
{ "toolPermissions": { "email": true } }
```

### Shell commands blocked

The security sandbox is filtering the command. Check the audit log for the specific block reason. If the command is legitimate, you can adjust the sandbox (with caution).

### SSRF errors on valid URLs

The URL may resolve to a private IP address. If you trust the domain, add it to `allowedDomains` in settings or enable `allowLocalhost` for local development.

### "Approval expired" — task stuck

The approval request timed out after 30 minutes. Resume the task:
```
/tasks                         # find the task
task_action <id> resume        # re-queue it
```

### Browser tool fails

Puppeteer needs Chromium. On Linux servers:
```bash
sudo apt install chromium-browser
# or let Puppeteer download it:
npx puppeteer browsers install chrome
```

---

## Dashboard Issues

### "Unauthorized" when opening dashboard

Enter the gateway token from `workspace/.gateway-token`. You can also view it:
```bash
cat workspace/.gateway-token
```

### Dashboard shows stale data

Click the **Refresh** button on the relevant panel. The dashboard does not auto-refresh.

### Can't toggle dangerous settings

Dangerous settings require typing `CONFIRM` in the confirmation modal. The text must match exactly (case-sensitive).

---

## Performance Issues

### Agent responds slowly

1. Check which model is configured — Opus is slower but smarter
2. Reduce `maxToolCallsPerMessage` to limit iteration depth
3. Use the `fast` tier (Haiku) for simple queries
4. Local Ollama models are limited by your hardware

### High memory usage

1. Check conversation thread sizes — long threads consume memory
2. Reduce the number of active file watchers
3. Limit the number of concurrent tasks

---

## Getting Help

If you can't resolve an issue:
1. Check the audit log in the dashboard (Audit panel)
2. Check the console output for error messages
3. Look at `workspace/logs/` for detailed audit entries
4. Open an issue on GitHub with the error message and steps to reproduce
