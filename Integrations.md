# Integrations

TETSUOBOT integrates with external services using free APIs. All integrations are disabled by default and require explicit configuration.

---

## Email (IMAP/SMTP)

Works with any email provider that supports IMAP and SMTP — Gmail, Outlook, Yahoo, ProtonMail Bridge, self-hosted.

### Gmail Setup

1. Enable 2-Factor Authentication on your Google account
2. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
3. Generate an app password for "Mail"
4. Configure TETSUOBOT:

| Setting | Value |
|---|---|
| IMAP Host | `imap.gmail.com` |
| IMAP Port | `993` |
| SMTP Host | `smtp.gmail.com` |
| SMTP Port | `587` |
| User | `your.email@gmail.com` |
| Password | The app password (not your Google password) |

### Outlook Setup

| Setting | Value |
|---|---|
| IMAP Host | `outlook.office365.com` |
| IMAP Port | `993` |
| SMTP Host | `smtp-mail.outlook.com` |
| SMTP Port | `587` |
| User | `your.email@outlook.com` |
| Password | Your Outlook password or app password |

### What the Agent Can Do

- **Read emails** — fetch recent/unread with subject, sender, and preview
- **Search emails** — by sender, subject, date range
- **Send emails** — compose and send with CC support

### Security Considerations

⚠️ Enabling email gives TETSUOBOT access to **all emails in your account** and the ability to **send emails as you**. This is a high-risk permission.

- Email content is wrapped with prompt injection guards
- Address validation prevents malformed recipients
- Consider using a dedicated email account for the agent

---

## GitHub

Uses GitHub's REST API. Free tier: **5,000 requests/hour** with a personal access token.

### Setup

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Generate a new token (classic) with scopes: `repo`, `read:user`
3. Enter the token in TETSUOBOT settings

### Capabilities

- **List repositories** — your repos or search public repos
- **Issues** — list issues, create new issues
- **Pull requests** — list PRs with status

### Rate Limits

| Auth | Limit |
|---|---|
| No token | 60 requests/hour |
| With token | 5,000 requests/hour |

---

## Mastodon

Mastodon is a federated, open-source social network. TETSUOBOT connects to any Mastodon instance.

### Setup

1. Go to your Mastodon instance → Preferences → Development → New Application
2. Set permissions: `read`, `write:statuses`, `push`
3. Copy the access token
4. Configure:
   - **Instance URL:** `https://mastodon.social` (or your instance)
   - **Access Token:** the token from step 3

### Capabilities

- **Read timeline** — see your home feed
- **Post toots** — with visibility control (public, unlisted, private, direct)
- **Check notifications** — mentions, favorites, boosts, follows

### Rate Limits

Mastodon has generous rate limits (300 requests/5 minutes for most endpoints). In practice, you won't hit them with normal agent use.

---

## Reddit

Uses Reddit's OAuth2 API. Free tier: **60 requests/minute**.

### Setup

1. Go to [reddit.com/prefs/apps](https://www.reddit.com/prefs/apps)
2. Create a new "script" application
3. Note the client ID (under the app name) and client secret
4. Configure TETSUOBOT with:
   - Client ID
   - Client Secret
   - Reddit username
   - Reddit password

### Capabilities

- **Read subreddits** — posts from any subreddit or front page (hot/new/top/rising)
- **Post to subreddits** — submit text posts
- **Check inbox** — messages and comment replies

### Token Management

TETSUOBOT handles OAuth2 token refresh automatically. The token is cached and refreshed when expired.

### Rate Limits

60 requests per minute per OAuth2 client. Each tool call uses 1 request.

---

## Configuration Methods

All integration credentials can be configured via:

1. **Setup wizard** — interactive prompts during initial setup
2. **Admin dashboard** — Integrations panel with masked credential fields
3. **Direct file editing** — `workspace/settings.json` → `integrations` section
4. **API** — `POST /admin/api/settings` with integration credentials in the patch

Credentials are stored in `workspace/settings.json`. In API responses, they are masked (showing only last 4 characters).
