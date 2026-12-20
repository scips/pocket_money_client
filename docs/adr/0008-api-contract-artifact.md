# ADR-0008: API contract artifact

- Status: open
- Date: 2026-12-20

## Context

The REST client is hand-typed in ADR-0003. If `pocket_money_server` publishes an
OpenAPI document, generating client types would remove drift between the two
repos.

## Decision

Pending. Default under consideration: generate TypeScript request/response
types from the server's OpenAPI document with a checked-in artifact and a
`pnpm regenerate:contract` script; CI fails on drift.

## Consequences / what would close this

- Confirm the server exposes a stable OpenAPI document and its URL.
- Decide the generator, output location, and drift-check command.
- Update AGENTS.md §5 and §9, README, and TASKS.md G2 in the same PR.

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · needed by:
[TASKS.md](../../TASKS.md) G2.
