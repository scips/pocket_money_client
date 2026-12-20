# ADR-0001: Clean layered layout

- Status: locked
- Date: 2026-12-20

## Context

The app must stay testable without a device or network, and domain rules must
not drift between screens. A flat component tree would couple business rules to
React Native and make the server model hard to mirror.

## Decision

Use a strictly one-way clean layered layout:
`presentation → application → domain ← data`, with `config` and `shared` as
leaves. `domain` is pure and declares repository interfaces; `data` implements
them and is injected at the `App.tsx` composition root. No cycles.

## Consequences

- Business rules are unit-testable in isolation; adapters can be swapped.
- Discipline is review-enforced in one package; a violation is a review blocker
  and persistent drift requires a new ADR to split packages.

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · delivery:
[TASKS.md](../../TASKS.md) G1.
