# Channel Requirements

OpenClaw supports multiple messaging channels. You only need to configure the ones you want to use.

## Built-in Channels

### Telegram
- **Token**: `TELEGRAM_BOT_TOKEN=123456:ABCDEF...`
- Create a bot via [@BotFather](https://t.me/BotFather) on Telegram

### Discord
- **Token**: `DISCORD_BOT_TOKEN=...`
- Create an application + bot at https://discord.com/developers/applications
- Store the raw token only (no `DISCORD_BOT_TOKEN=` prefix in the value itself)

### Slack
- **Tokens**: `SLACK_BOT_TOKEN=xoxb-...` and `SLACK_APP_TOKEN=xapp-...`
- Create a Slack app at https://api.slack.com/apps with socket mode enabled

### Signal
- Configured via `openclaw` CLI config (no env variable — uses linked Signal account)

### iMessage
- macOS only; requires the OpenClaw Mac app with Accessibility permissions

### Web (WhatsApp web)
- Configured via `openclaw login` — scans a QR code to link your WhatsApp account

## Extension Channels (plugins)

Install these as separate npm packages:

| Channel | Package |
|---------|---------|
| Microsoft Teams | `@openclaw/msteams` |
| Matrix | `@openclaw/matrix` |
| Zalo | `@openclaw/zalo` |
| Voice Call | `@openclaw/voice-call` |

Install a plugin extension:
```sh
openclaw plugin install @openclaw/<name>
```

## Channel Docs

Full per-channel setup guides live in `docs/channels/`.
