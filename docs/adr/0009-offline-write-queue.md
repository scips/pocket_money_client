# ADR-0009: Offline write queue and conflict UX

- Status: deferred
- Date: 2026-12-20

## Context

ADR-0004 makes reads work offline. Writes are server-first, so a lost network
during claim/approve currently fails visibly. A queue would improve the
experience but introduces conflict resolution.

## Decision

Pending. Default under consideration: keep writes server-authoritative; on
412, surface a `conflict` error and offer an explicit "Resync" action. A real
offline queue is deferred until the server's conflict semantics are confirmed.

## Consequences / what would close this

- Decide whether the server supports idempotency keys and client-generated
  operation IDs.
- Define UX for queued, failed, and conflicting operations.
- Update AGENTS.md §7/§10 and TASKS.md G5 in the same PR.

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · needed by:
[TASKS.md](../../TASKS.md) G5.
