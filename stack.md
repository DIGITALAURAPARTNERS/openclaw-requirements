# Stack & Toolchain Requirements

## Runtime

| Requirement | Version | Notes |
|-------------|---------|-------|
| Node.js | **22+** | Required minimum; both Node and Bun paths must work |
| Bun | Latest | Preferred for TypeScript execution, scripts, dev, tests |
| pnpm | Latest | Primary package manager (`pnpm install`) |

## Languages

- **TypeScript** (ESM, strict mode) — main codebase
- **Swift** — macOS and iOS companion apps (`apps/macos`, `apps/ios`)
- **Kotlin** — Android app (`apps/android`)

## Key Tools

| Tool | Purpose |
|------|---------|
| `pnpm` | Dependency management and workspace scripts |
| `bun` | Fast TS execution (`bun <file.ts>`, `bunx <tool>`) |
| `oxlint` | Linting |
| `oxfmt` | Formatting |
| `vitest` | Unit and integration tests |
| `prek` | Pre-commit hooks (`prek install`) |

## Platform Notes

- **macOS app**: Xcode required; do not build over SSH (must run directly on a Mac)
- **iOS**: real device preferred over simulator; Xcode + Apple Developer account needed
- **Android**: real device preferred; Android Studio + SDK needed
- **Docker**: optional, used for gateway and sandbox environments

## Patched Dependencies

Any dependency listed in `pnpm.patchedDependencies` must use an **exact version** (no `^` or `~`).
Do not update patched deps without explicit approval.
