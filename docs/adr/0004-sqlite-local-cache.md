# ADR-0004: SQLite local cache

- Status: locked
- Scope: in EPIC-1 the local store is authoritative, not a disposable cache;
  see [ADR-0011](0011-local-allowance-epic.md).
- Date: 2026-12-20

## Context

Screens should render instantly and tolerate brief network loss, but the server
must remain the single source of truth. Storing tokens in a database would
widen the secret surface.

## Decision

Use `op-sqlite` as a disposable read-through cache of server data, selected by
`makeRepositories()` in `App.tsx`. Every cache mutation is one SQLite
transaction. Tokens go only to `expo-secure-store`. The schema lives once in
`src/data/sqlite/schema.ts`; schema changes require a migration and an ADR.

## Consequences

- Fast cold starts and a safe offline read path; writes are server-first then
  reconciled.
- The cache can always be deleted and rebuilt, so no client backup runbook is
  needed. Offline write queuing is deferred (ADR-0009).

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · delivery:
[TASKS.md](../../TASKS.md) G3.
