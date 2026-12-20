# Tasks

Implementation checklist for `pocket_money_client`. **This file is the single
source of truth for implementation status**: AGENTS.md states the direction and
rules; README.md describes install/use; ARCHITECTURE.md holds diagrams. Every
step below carries a `[ ]` / `[x]` marker; do not restate progress in the other
documents.

**Working protocol**

- **Checkpoints (⏸):** after each group the agent **asks the maintainer to
  continue** before starting the next group (keeps work reviewable).
- TDD per [AGENTS.md §12](AGENTS.md#12-testing-policy-tdd): failing test first,
  then minimal code, same PR.
- Every group ends with: gates green (`typecheck`, `lint`, `format:check`,
  `test:coverage`, `build`), `CHANGELOG.md` entry per
  [AGENTS.md §14](AGENTS.md#14-changelog--versioning), and this file updated.
- Open decisions (AGENTS.md §16) are consulted at the group that needs them, at
  the preceding ⏸ checkpoint.

## Finish plan (v0.1.0)

Decisions locked 2026-12-20 (docs-only, done): clean layered React Native /
TypeScript stack, REST over HTTPS with JWT, disposable SQLite cache, TDD with
strict TypeScript, env config + EAS Build, and safe-default constraints.
EPIC-1 is the first user-visible slice: a parent-only, local-only allowance
tracker ([ADR-0011](docs/adr/0011-local-allowance-epic.md)); server integration
follows in later groups.

- [x] Step 0 (docs-only): ADRs + updates to AGENTS.md, README.md, TASKS.md,
      CHANGELOG.md. No behavior changed.

## G1 — Scaffold & toolchain

⏸ checkpoint after this group (asks: "Does the Expo/RN skeleton, dependency set,
and folder layout match expectations before we build on it?")

- [ ] Init Expo SDK 52 / RN 0.76 app with the TypeScript strict template; pnpm;
      pin versions in `package.json` / `pnpm-lock.yaml`
- [ ] Add `tsconfig.json`, ESLint, Prettier, Jest + React Native Testing
      Library; wire the scripts listed in AGENTS.md §5
- [ ] Create layer folders (`presentation`, `application`, `domain`, `data`,
      `config`, `shared`) with `index.ts` façades
- [ ] Add `app.config.ts` env wiring + `.env.example`; gitignore `.env*`; set up
      the EAS project config
- [ ] gates green; CHANGELOG entry

## G2 — EPIC-1: Local allowance tracker (parent-only)

Decisions: ADR-0011 (locked) — on-device only, no server/auth, whole-period
accrual, payouts recorded directly by the parent.

⏸ checkpoint after this group (asks: "Do the accrual math, payout rule, and
parent-only UI match how you actually hand out allowance before we add sync?")

- [ ] Red → green: `Result<T,E>`, `AppError` (`validation`, `notFound`,
      `unknown`), and injectable `clock` in `src/shared` — tests first
- [ ] Red: accrual tests in `src/domain/entities/allowance.test.ts` — weekly
      every 7 days from `startDate`, monthly same day-of-month clamped to short
      months, no proration, "as of" date injected via `clock`
- [ ] Green: pure `accruedInstallments` / `availableBalance` in
      `src/domain/entities/allowance.ts`; UTC + RFC 3339, money in minor units
- [ ] Red → green: `Payout` invariants in `src/domain/entities/payout.test.ts` —
      positive amount, not above available balance at `paidAt`, append-only
- [ ] `ChildProfile`, `Allowance`, `Payout` repository interfaces in
      `src/domain/repositories` (no RN/IO imports)
- [ ] SQLite schema + transaction-safe adapters in `src/data/sqlite`; same
      `__tests__/repository.contract.test.ts` against fake + SQLite backends
- [ ] Use-cases: list children, define/update allowance, balance as of a date,
      record payout (rejects overdraw with a safe `validation` error)
- [ ] Parent-only UI: child list, allowance form (amount/currency/cadence/start
      date), balance dashboard (accrued / paid out / available), payout form
- [ ] Local-only guard: no network calls, no auth, no token storage in this
      slice (ADR-0011); verify by review and a test importing no `data/api`
- [ ] gates green; CHANGELOG entry for v0.1.0

## G3 — Auth & API client

Needs decision(s): ADR-0008 (API contract artifact — is a generated OpenAPI
client available from `pocket_money_server`?); ADR-0009 (conflict UX) applies
when writes go online.

- [ ] `config` env parsing + API version pin (`supportedApiMajor`)
- [ ] Typed REST client (`GET` / `POST` / `PATCH`, `If-Match`, 400/412 mapping)
      in `data/api`; extend `AppError` with `network`, `auth`, `conflict`
- [ ] JWT auth: in-memory access token, refresh token in `expo-secure-store`,
      single-flight refresh, logout clears both
- [ ] Contract tests for error mapping + refresh (fake HTTP)
- [ ] gates green; CHANGELOG entry
- ⏸ checkpoint (asks: "Are the auth flow and API error mapping the contract we
      want to build the UI against?")

## G4 — Chores domain & remaining use-cases

- [ ] Entities + value objects: `Chore`, `LedgerEntry`, chore status graph,
      invariants (allowance side is already covered in G2)
- [ ] Chore repository interfaces + `chores` / `ledger` tables and migrations in
      `src/data/sqlite`
- [ ] Use-cases: list chores, claim/approve chore, ledger sync from server;
      reconcile local `Allowance`/`Payout` rows with server versions
- [ ] Contract suite extended to the new repositories; domain branch coverage
      ≥95%
- [ ] gates green; CHANGELOG entry
- ⏸ checkpoint (asks: "Do the entity fields and chore status transitions match
      the server's model?")

## G5 — Server-backed UI features

- [ ] Navigation + providers (query client, auth, theme) in the `App.tsx`
      composition root; parent login flow
- [ ] Chore screens: list/filter, claim (child), approve (parent), reward display
- [ ] Online allowance/payout flows with sync status and 412 resync UX per
      ADR-0009
- [ ] Loading/empty/error states via `Result`; safe error messages only
- [ ] Presentation tests (RNTL) for each flow; accessibility labels
- [ ] gates green; CHANGELOG entry
- ⏸ checkpoint (asks: "Ready to lock the online UI flows before hardening?")

## G6 — Polish & security

Needs decision(s): ADR-0009 (offline write queue / conflict UX), ADR-0010
(certificate pinning)

- [ ] Offline handling: finalize queue/conflict UX per ADR-0009
- [ ] Apply the [AGENTS.md §11](AGENTS.md#11-security-rules) checklist to every
      surface; no secrets/PII in logs
- [ ] EAS Build profiles + EAS Update channel; CI workflow mirroring
      `pnpm ci:local`
- [ ] Performance pass (list virtualization, cache invalidation); docs/ADRs
      reconciled
- [ ] Release: annotated tag + CHANGELOG dated section
- [ ] gates green; CHANGELOG entry

## Decisions (mirrors AGENTS.md §16)

| # | Decision | Default | Needed by / status |
|---|---|---|---|
| ADR-0001 | Layer layout | Clean layered, one-way, domain pure | locked — G1 |
| ADR-0002 | Stack | React Native + TS on Expo; pnpm | locked — G1 |
| ADR-0003 | Interface / auth | Mobile UI over REST/HTTPS + JWT in secure store | locked — G3 (EPIC-1 exempt) |
| ADR-0004 | Storage | op-sqlite; authoritative in EPIC-1, cache after sync | locked — G2/G4 |
| ADR-0005 | Standards profile | BCP14, SemVer, ISO4217, RFC3339, JWT binding | locked — G1 |
| ADR-0006 | Quality policy | TDD, strict TS, ≥80% coverage | locked — G1 |
| ADR-0007 | Config / deploy | Env via app.config.ts; EAS Build | locked — G1/G6 |
| ADR-0008 | API contract artifact | Generated OpenAPI client types | open — needed by G3 |
| ADR-0009 | Offline write queue / conflict UX | Server-authoritative resync on 412 | deferred — needed by G5/G6 |
| ADR-0010 | Certificate pinning | Defer to production release | deferred — needed by G6 |
| ADR-0011 | First EPIC — local allowance tracker | Parent-only on-device; whole-period accrual; direct payouts; no auth | locked — G2 |
