# LensMate — software track

Monorepo for the LensMate software: Expo companion app, protocol schema, core domain logic, provider broker, virtual glasses simulator, ESP-IDF firmware, end-to-end tests and documentation.

## Layout

| Path                | Purpose                                              |
| ------------------- | ---------------------------------------------------- |
| `apps/mobile`       | Expo app (iOS and Android)                           |
| `packages/core`     | Pure TypeScript domain logic                         |
| `packages/protocol` | Versioned Protocol Buffers schema and drift check          |
| `services/broker`   | Server-side provider broker (planned)                |
| `tools/simulator`   | Virtual glasses simulator used by the mobile app                            |
| `firmware`          | ESP-IDF firmware (planned, host-testable parts only) |
| `e2e`               | Maestro flows (planned)                              |
| `docs`              | Architecture, decisions, runbooks                    |

## Commands

```bash
pnpm install --frozen-lockfile
pnpm typecheck
pnpm check:schema
pnpm test
```

Requires Node.js 22 or later and the pnpm version in `packageManager`.

## Runtime and verification boundaries

The Expo companion app uses the shared core and versioned protocol. The virtual glasses simulator supplies a software-only device path. Run the checks above to validate types, the checked-in protocol schema, and the root and mobile suites. Passing those checks does not verify a physical device, mobile development build, or live provider hosting.

The planned hosted broker and end-to-end device work are tracked separately in `PROGRESS.md`.

## Rules

- Never commit secrets, keys, `.env` files, recordings, photos or personal data.
- Never commit repository names or links into documents or commit messages.
- Owner approvals are recorded in `blocker.txt`; agents do not edit approved entries.

Status and evidence: see `PROGRESS.md`.
