# Environment Variables

Copy `.env.example` to `.env` and fill in the values you need.

> **Never commit `.env` to git.** It is already in `.gitignore`.

## Precedence (highest → lowest)

1. Process environment
2. `./.env`
3. `~/.openclaw/.env`
4. `openclaw.json` `env` block

## Gateway Auth

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENCLAW_GATEWAY_TOKEN` | Yes (if gateway binds beyond loopback) | Long random token — generate with `openssl rand -hex 32` |
| `OPENCLAW_GATEWAY_PASSWORD` | No | Alternative auth mode (use token OR password, not both) |

## Model Provider API Keys

Set **at least one** provider key.

| Variable | Provider |
|----------|----------|
| `ANTHROPIC_API_KEY` | Anthropic (Claude) |
| `OPENAI_API_KEY` | OpenAI |
| `GEMINI_API_KEY` | Google Gemini |
| `OPENROUTER_API_KEY` | OpenRouter |
| `GOOGLE_API_KEY` | Google (alternative) |

Multiple keys per provider are supported via `ANTHROPIC_API_KEYS=key1,key2`, etc.

## Messaging Channels

Only set variables for channels you enable. See [channels.md](channels.md) for full per-channel setup.

| Variable | Channel |
|----------|---------|
| `TELEGRAM_BOT_TOKEN` | Telegram |
| `DISCORD_BOT_TOKEN` | Discord |
| `SLACK_BOT_TOKEN` + `SLACK_APP_TOKEN` | Slack |
| `MATTERMOST_BOT_TOKEN` + `MATTERMOST_URL` | Mattermost |

## Optional Tools & Voice

| Variable | Purpose |
|----------|---------|
| `BRAVE_API_KEY` | Brave Search tool |
| `PERPLEXITY_API_KEY` | Perplexity search |
| `FIRECRAWL_API_KEY` | Firecrawl web scraping |
| `ELEVENLABS_API_KEY` | ElevenLabs voice |
| `DEEPGRAM_API_KEY` | Deepgram speech-to-text |

## Path Overrides (optional)

| Variable | Default |
|----------|---------|
| `OPENCLAW_STATE_DIR` | `~/.openclaw` |
| `OPENCLAW_CONFIG_PATH` | `~/.openclaw/openclaw.json` |
| `OPENCLAW_HOME` | `~` |
| `OPENCLAW_LOAD_SHELL_ENV` | (unset) — set to `1` to import shell profile env |
