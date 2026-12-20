# ADR-0010: Certificate pinning

- Status: deferred
- Date: 2026-12-20

## Context

The app handles family financial data over HTTPS. Pinning would harden
transport but complicates certificate rotation and EAS updates during early
development.

## Decision

Pending. Default: defer until the first production release; enforce HTTPS /
TLS 1.2+ in the meantime (AGENTS.md §11).

## Consequences / what would close this

- Define the pin set, rotation runbook, and failure behaviour.
- Decide whether Expo/EAS supports the chosen pinning approach for both
  platforms.
- Update AGENTS.md §11 and TASKS.md G5 in the same PR.

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · needed by:
[TASKS.md](../../TASKS.md) G5.
