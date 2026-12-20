# ADR-0006: Quality policy

- Status: locked
- Date: 2026-12-20

## Context

The domain has non-trivial invariants (money, chore transitions) that must not
regress as UI features are added.

## Decision

TDD — red → green → refactor in one PR. Strict TypeScript (`noImplicitAny`,
`noUncheckedIndexedAccess`), ESLint + Prettier, warning-free `tsc --noEmit`,
Jest + RNTL. Coverage gates: ≥80% lines/statements overall, ≥95% branches in
`domain`, no regressions. GitHub Actions gates all changes.

## Consequences

- Slower first draft, cheaper maintenance; domain changes are well protected.
- Coverage gates are CI-enforced; raising them requires updating this ADR and
  AGENTS.md §12.

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · delivery:
[TASKS.md](../../TASKS.md) G1.
