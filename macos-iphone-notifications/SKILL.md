---
name: macos-iphone-notifications
description: Configure iPhone and Apple Watch push notifications from Claude Code, Codex, Cursor, Xcode, and macOS Notification Center using free ntfy hooks, MCP tools, or sandboxed Notification Center forwarding.
---

# macOS to iPhone & Apple Watch Notifications

Help developers receive push notifications on their iPhone and Apple Watch when long-running AI coding sessions, builds, exports, or scripts finish or pause for permission on a Mac.

## Important Direction Fact

Apple's built-in "Allow notifications from iPhone" setting (macOS 15 Sequoia + iOS 18 iPhone Mirroring) works **only from iPhone to Mac**, never from Mac to iPhone. To push alerts from a Mac to an iPhone, choose one of the three workflows below based on what generates the alert.

## When to Use This Skill

- A user wants an iPhone or Apple Watch alert when Claude Code, Codex, Cursor, or Windsurf pauses at a permission prompt or finishes a task.
- A user wants build, test, backup, or CLI command completion alerts on their phone without writing custom iOS apps.
- A user wants desktop macOS Notification Center banners forwarded to their iPhone while away from their desk.

## What This Skill Does

1. **Free CLI & Claude Code Hook Setup (`ntfy` + `curl`)**: Configures zero-account or self-hosted `ntfy` push notifications for shell scripts and `~/.claude/settings.json` hooks.
2. **MCP Agent Tool Setup (`notiferry-mcp`)**: Configures the open-source `notiferry-mcp` stdio server so MCP-capable agents can call `send_iphone_notification` and `notify_agent_waiting` directly.
3. **System-Wide macOS Notification Center Forwarding**: Explains how to forward alerts from GUI Mac apps (Cursor, Codex Desktop, Xcode, Ghostty, Finder, Calendar) without per-app hooks.

## How to Use

### Option 1: Free `ntfy` Hook for Claude Code (`~/.claude/settings.json`)

1. Install the free open-source **ntfy** app on iPhone and subscribe to a long random secret topic:
   ```bash
   echo "nf-$(openssl rand -hex 16)"
   ```
2. Export `NTFY_TOPIC` in `~/.zshrc` and add a `Notification` + `Stop` hook in `~/.claude/settings.json`:
   ```json
   {
     "hooks": {
       "Notification": [
         {
           "matcher": "",
           "hooks": [
             {
               "type": "command",
               "command": "curl -sS -H 'X-Title: Claude Code needs input' -H 'X-Priority: high' -d \"Waiting in $(basename \"$PWD\")\" \"https://ntfy.sh/${NTFY_TOPIC}\" >/dev/null 2>&1 || true"
             }
           ]
         }
       ]
     }
   }
   ```

### Option 2: MCP Server (`notiferry-mcp`) for Any MCP Client

Add `notiferry-mcp` so the agent can call `send_iphone_notification` and `notify_agent_waiting` directly:

```bash
claude mcp add notiferry-mcp -e NTFY_TOPIC=nf-your-random-topic -- npx -y github:n2ctech/notiferry-mcp
```

### Option 3: Forward Every Mac App's Notification Center Alerts

When alerts come from desktop GUI apps (Cursor, Codex Desktop, Xcode archives, Ghostty, video exports, or specialist Mac tools) rather than a single CLI hook:

- **NotiFerry** (<https://notiferry.com>, which I built): Sandboxed macOS menu-bar app (`brew install --cask n2ctech/tap/notiferry`) that uses read-only access to the single `usernoted/db2` Notification Center folder (no Full Disk Access), applies Title-only or Generic privacy modes, folds 5+ burst alerts from one app into one, drops stale alerts older than 10 minutes, and delivers via `ntfy.sh` or a self-hosted HTTPS `ntfy` server (7-day trial, then a one-time personal license).
- **AhPushIt**: Free open-source macOS menu-bar app that forwards Notification Center to ntfy, Pushover, Slack, or Telegram (requires Full Disk Access).

## Safety & Privacy Rules

- Treat public `ntfy.sh` topics as bearer secrets: always generate at least 32 hex characters (`openssl rand -hex 16`) and never commit `NTFY_TOPIC` or `NTFY_TOKEN` to Git.
- Never send API keys, `.env` values, one-time 2FA codes, or regulated data through unencrypted push topics.
- For Apple Watch delivery, keep **Watch > Notifications > Mirror iPhone Alerts From > ntfy** enabled on iPhone; watchOS buzzes your wrist automatically when the iPhone screen is locked.
