# Developer Setup

## 1. Clone the repo

```sh
git clone https://github.com/openclaw/openclaw.git
cd openclaw
```

## 2. Install dependencies

```sh
pnpm install
# or: bun install
```

## 3. Configure environment

```sh
cp .env.example .env
# Edit .env and fill in at least one model provider API key
# and your OPENCLAW_GATEWAY_TOKEN
```

See [env.md](env.md) for the full variable reference and [channels.md](channels.md) for per-channel tokens.

## 4. Install pre-commit hooks

```sh
prek install
```

## 5. Run the CLI in dev mode

```sh
pnpm openclaw ...
# or
pnpm dev
```

## 6. Run tests

```sh
pnpm test
# with coverage:
pnpm test:coverage
```

## 7. Type-check and lint

```sh
pnpm build      # type-check + build
pnpm tsgo       # TypeScript checks only
pnpm check      # lint + format check
pnpm format:fix # auto-fix formatting
```

## Common Commands Reference

| Command | What it does |
|---------|-------------|
| `pnpm install` | Install all dependencies |
| `pnpm dev` | Run CLI in dev mode |
| `pnpm build` | Type-check and build |
| `pnpm test` | Run unit/integration tests |
| `pnpm check` | Lint + format check |
| `pnpm format:fix` | Auto-fix formatting |
| `prek install` | Install pre-commit hooks |

## Troubleshooting

- Run `openclaw doctor` for config/service diagnostics (see `docs/gateway/doctor.md`)
- If `node_modules` is missing or commands fail with "not found", run `pnpm install` and retry
- For gateway issues: check `tail -n 120 /tmp/openclaw-gateway.log`
