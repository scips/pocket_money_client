# ADR-0007: Config and deployment

- Status: locked
- Date: 2026-12-20

## Context

Build and runtime settings differ between dev, staging, and production, and
secrets must not enter source control.

## Decision

Read `EXPO_PUBLIC_*` env values through `app.config.ts` into `src/config`.
Build and publish iOS/Android with EAS Build and EAS Update channels. `.env`
files are gitignored; EAS Secrets hold CI values. The client owns no backups
and exposes no ports.

## Consequences

- `EXPO_PUBLIC_*` values are public by design — secrets never use them.
- A new environment or channel requires a config change and this ADR update.

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · delivery:
[TASKS.md](../../TASKS.md) G1 and G5.
