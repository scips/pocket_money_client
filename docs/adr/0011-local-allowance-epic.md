# ADR-0011: First EPIC — local allowance tracker

- Status: locked (EPIC-1 scope)
- Date: 2026-12-20

## Context

The full product is a client of `pocket_money_server` (ADR-0003) with a
disposable SQLite cache (ADR-0004). That contract assumes login, a network, and
a server that owns all data. The first EPIC needs to be usable immediately and
locally: a parent tracks allowance without any server or account. Building the
whole backend contract first would delay the core feature and couple its rules
to auth and transport.

## Decision

For EPIC-1 only:

- The app is **parent-only, on-device, offline**: no server calls, no login, no
  tokens. ADR-0003/0004 remain the target contract but are explicitly deferred.
- **Local SQLite is authoritative** for `ChildProfile`, `Allowance`, and
  `Payout`; `makeRepositories()` injects on-device adapters. OS backup covers
  app data; no in-repo backup runbook.
- A parent defines one active allowance per child: `amountMinor`, ISO 4217
  `currency`, `cadence` (`weekly`/`monthly`), and `startDate`.
- Accrual is in **whole periods from `startDate`**, no proration:
  - weekly installments = `floor(daysSince(startDate) / 7)`;
  - monthly installments = whole calendar anniversaries of `startDate`, with the
    day clamped to the last day of short months;
  - `accrued(asOf) = installments × amountMinor`; before `startDate`, zero.
- `availableBalance(asOf) = accrued(asOf) − Σ payouts with paidAt ≤ asOf`.
- "Kid asks for money" is modeled as the **parent recording a payout directly**
  (amount + optional note). A payout MUST be positive and MUST NOT exceed the
  available balance at `paidAt`; payouts are append-only; overdraws produce a
  safe `validation` error.
- All dates are UTC / RFC 3339; "now" comes from the injected clock. Money is
  integer minor units.
- Chores, login, and sync remain out of scope for this EPIC.

## Consequences

- The allowance and payout rules are pure domain functions, testable without a
  device, network, or clock — matching ADR-0006 (TDD).
- Local data has no remote backup in this EPIC; losing the device loses data.
- Server integration (later groups) must reconcile local rows with server
  versions; ADR-0009 covers that conflict UX.
- This is a temporary mode: ADR-0003/0004 become binding again once sync lands.

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · delivery:
[TASKS.md](../../TASKS.md) G2.
