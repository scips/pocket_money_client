# AGENTS.md

Binding instructions for AI coding agents working in this repository
(humans welcome too). Precedence: **cited standards > this file > convenience**.
[README](README.md) carries human/operator context; this file carries the rules;
[ARCHITECTURE.md](ARCHITECTURE.md) carries diagrams; [TASKS.md](TASKS.md) is the
single source of truth for status. Do not duplicate status here.

## 1. Project

`pocket_money_client` is a React Native mobile app for families to track
allowance and chores. Consumers: parents (and, later, children). The UI lives in
this repo.
EPIC-1 ([ADR-0011](docs/adr/0011-local-allowance-epic.md)) runs fully on-device:
parent-only, no server, no login, with local SQLite authoritative until server
integration in a later EPIC.
This file states direction and rules only: module layout (§3), one-way
dependencies (§6), binding standards (§8), decisions (§16). Release history and
current version live in `CHANGELOG.md`; delivery status lives in `TASKS.md`.

## 2. Non-negotiables

1. **Test-driven development.** For every new behavior and bug fix: failing
   test first, then minimal code to pass, then refactor; both in the same PR.
2. **Standards first.** §8 are normative; deviation needs an ADR + this file.
3. **Security is a feature.** Tokens live only in `expo-secure-store`; HTTPS
   only; no secrets, PII, or raw server error bodies in logs, telemetry, or UI.
4. **Documentation lives with the code.** Public domain/application APIs carry
   JSDoc; every ADR records the *why*, not the *what*.
5. **Strict TypeScript.** `strict`, `noImplicitAny`, `noUncheckedIndexedAccess`;
   no `any` (use `unknown` + a guard), no non-null assertions outside tests, no
   `console` in committed code.
6. **Small files.** One primary type/concern per file; aim ≤ 300 lines; split
   grab-bags.
7. **Session hygiene.** Start: `pnpm check:base` as baseline; end: re-run and
   diff to report exactly which files changed.

## 3. Repository map

```
pocket_money_client/
├── package.json                 Expo/RN manifest + pinned deps
├── app.json  app.config.ts      Expo config; env-driven values
├── tsconfig.json  .eslintrc.cjs  .prettierrc  strict TS + lint/format
├── AGENTS.md  README.md  ARCHITECTURE.md  TASKS.md  CHANGELOG.md
├── App.tsx                      root component; providers + composition root
├── src/
│   ├── presentation/            screens, components, navigation (RN-only)
│   │   ├── navigation/          navigators + route types
│   │   ├── allowance/           allowance screens/components
│   │   └── chores/              chore screens/components
│   ├── application/             use-cases, query hooks; orchestration
│   │   └── usecases/            one use-case per file
│   ├── domain/                  entities, value objects, repo interfaces (pure)
│   │   ├── entities/            ChildProfile, Allowance, Payout, Chore, LedgerEntry
│   │   └── repositories/        interfaces only — no I/O, no RN imports
│   ├── data/                    REST client, SQLite repos, mappers (adapters)
│   │   ├── api/                 typed HTTPS client, JWT interceptors
│   │   └── sqlite/              schema + repository implementations
│   ├── config/                  env + constants (leaf; imports nothing above)
│   └── shared/                  Result, AppError, clock, money utilities
├── docs/adr/                    ADR-0001-….md, one decision per file
├── scripts/                     check:base, CI helper scripts
├── assets/                      images/fonts
└── __tests__/                   cross-cutting tests; co-located *.test.ts elsewhere
```

**Dependency rule (strictly one-way):**
`presentation → application → domain ← data`, with `config` and `shared` as leaves.
`domain` imports only `shared`/`config` types and MUST NOT import React Native,
`data`, or `application`. `data` implements interfaces declared in `domain` and
is injected at the composition root (`App.tsx`). `presentation` never imports
`data` directly; it goes through `application`. No cycles. This is a
review-enforced convention in one package; flag violations in review, split into
packages via ADR if discipline breaks down.

## 4. Toolchain

- TypeScript **5.6+**, pinned in `package.json` / `pnpm-lock.yaml`.
- React Native **0.76+** on Expo SDK **52+**; Node **20 LTS**; package manager **pnpm**.
- Idioms expected: discriminated unions for state, `Result<T,E>` instead of
  thrown control-flow across layers, pure functions in `domain`, hooks only in
  `presentation`/`application`, dependency injection via props/providers.
- Style: Prettier defaults; ESLint with `@typescript-eslint` strict + import/order
  rules.

## 5. Commands

| Task | Command |
|---|---|
| Build | `pnpm build` (Expo `export`) |
| Run | `pnpm start` (Expo dev server) → iOS/Android simulator or device |
| All tests | `pnpm test` |
| One test / module | `pnpm test -- src/domain/entities/chore.test.ts` |
| Lint | `pnpm lint` |
| Format | `pnpm format` (`pnpm format:check` in CI) |
| Docs | `pnpm typecheck` (`tsc --noEmit`, warning-free) |
| Coverage | `pnpm test:coverage` (≥ 80% lines/statements) |
| Regenerate contract | N/A — no generated contract artifact (ADR-0008 open) |
| Integrity snapshot | `pnpm check:base` (typecheck + lint + tests + git status) |
| Local CI mirror | `pnpm ci:local` |

CI gates — ALL must pass before merge: `typecheck`, `lint`, `format:check`,
`test:coverage` (≥80%, no regressions), `build` (Expo export). Provider: GitHub
Actions.

## 6. Architecture rules

- **Layout (settled)** ([ADR-0001](docs/adr/0001-clean-layered-layout.md)): clean
  layered `presentation → application → domain ← data`; `config`/`shared` are leaves.
- **`domain` is pure.** No I/O, no React Native types, no `data` imports; entities
  and repository interfaces only. Business rules (status transitions, money
  invariants) live here and are unit-tested without devices or network.
- **Storage is an interface** — `src/domain/repositories/` declares the seams:

  ```ts
  interface ChoreRepository {
    listByChild(childId: string): Promise<Result<Chore[], AppError>>;
    getById(id: string): Promise<Result<Chore, AppError>>;
    save(chore: Chore): Promise<Result<Chore, AppError>>;
  }
  ```

  Backends are selected at composition time in `App.tsx` — no backend logic in
  the interface layer. API and SQLite implementations live in `src/data/`.
- **`config` is a leaf.** Env/constants only; imports nothing from `src/`.
- **Errors:** `AppError` discriminated union (`validation`, `notFound`,
  `network`, `auth`, `conflict`, `unknown`); map every error kind to a safe
  client message — raw server/driver messages MUST NOT reach the UI.
- **Time:** UTC everywhere; serialize as RFC 3339 with `Z`; clock behind one
  injectable seam (`shared/clock.ts`) so tests can fake "now".
- **Money:** integer minor units + ISO 4217 currency; never floating point for
  amounts; formatting only at the presentation edge.

## 7. Data model (binding)

| Entity | Key fields | Notes |
|---|---|---|
| `ChildProfile` | `id`, `displayName`, `familyId?`, `avatarUrl?`, `createdAt`, `updatedAt`, `version` | Mirror of server profile; `familyId` optional while local-only |
| `Allowance` | `id`, `childId`, `amountMinor`, `currency`, `cadence` (`weekly`/`monthly`), `startDate`, `active`, `version` | One active allowance per child |
| `Payout` | `id`, `childId`, `amountMinor`, `currency`, `paidAt`, `note?` | Parent-recorded cash out; append-only; reduces available balance |
| `Chore` | `id`, `familyId`, `assigneeId`, `title`, `description?`, `rewardMinor`, `currency`, `status`, `dueDate?`, `version`, timestamps | Status graph below |
| `LedgerEntry` | `id`, `childId`, `type` (`allowance`/`chore`/`adjustment`), `amountMinor`, `currency`, `referenceId`, `createdAt` | Append-only; balance is derived |

Normative invariants:

- Amounts are non-negative integers in minor units with a valid ISO 4217 code.
- Exactly one **active** allowance per child.
- Allowance accrues in whole periods from `startDate`: weekly every 7 days,
  monthly on the same day-of-month (clamped to the last day of short months);
  partial periods do not accrue.
- `availableBalance(asOf) = accrued(asOf) − Σ payouts paid by asOf`. A payout
  MUST be positive and MUST NOT exceed the available balance at `paidAt`;
  payouts are append-only.
- Chore status transitions ONLY `open → claimed → approved → paid`; no skips,
  no backward transitions; `approved` requires a reviewer (parent).
- `version` increments on every stored mutation; the server is authoritative
  and a local write is reconciled against the server version (conflict →
  `conflict` error kind) once online.
- Local data is disposable after server integration; in EPIC-1 it is
  authoritative on-device ([ADR-0011](docs/adr/0011-local-allowance-epic.md)).

Accrual (EPIC-1, [ADR-0011](docs/adr/0011-local-allowance-epic.md)): weekly =
`floor(daysSince(startDate) / 7)` installments; monthly = whole calendar
anniversaries of `startDate`; no proration. All dates are UTC; "today" comes
from the injected clock.

Lifecycle graph (chores):

```mermaid
stateDiagram-v2
    [*] --> open
    open --> claimed: child claims
    claimed --> approved: parent approves
    approved --> paid: server pays out
    paid --> [*]
```

- `version` increments on every stored mutation; `ETag` derives deterministically
  from `version`.

## 8. Standards (normative)

| Standard | Reference | Rule in this repo |
|---|---|---|
| BCP 14 keywords | [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) | MUST / MUST NOT / SHOULD / MAY as stated in §2 |
| Semantic Versioning | [SemVer 2.0.0](https://semver.org/) | App releases and CHANGELOG sections (§14) |
| Currency codes | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) | All money fields use a valid alpha-3 code |
| Timestamps | [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) | UTC with `Z`, never local time in the wire model |
| JWT | [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) | Access token format; claims validated locally before use |
| HTTP semantics | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) | REST verbs/statuses; HTTPS only (no plaintext) |

The binding/reference status of each row is defined by
[ADR-0005](docs/adr/0005-standards-profile.md): all rows are **binding** except
RFC 9110, which is **reference** for client behaviour (the server defines the
contract).

## 9. Interface / API contract (rules)

Screens are the only surface; there is no public library or CLI.

**EPIC-1 — N/A — local-only parent app:** no network calls, no tokens, no login
([ADR-0011](docs/adr/0011-local-allowance-epic.md)). The REST rules below become
binding when server integration lands.

`GET` / `POST` / `PATCH` JSON over HTTPS to `pocket_money_server`, versioned by
URL prefix `/v1`.

- **Auth:** Bearer JWT in `Authorization`; access token in memory, refresh token
  in `expo-secure-store`; refresh on 401 with a single-flight lock; logout
  clears both. ([ADR-0003](docs/adr/0003-rest-https-jwt-interface.md))
- **Concurrency:** send `If-Match: <version>` on mutations → 400 absent / 412
  mismatch; map 412 to the `conflict` error kind and offer a resync.
- **Validation:** deny unknown fields; validate domain invariants before send;
  bad input maps to `validation` (never silently dropped).
- All error bodies are safe and uniform; 5xx details generic, specifics to logs
  (redacted).
- Versioning: base URL carries `/v1`; the client pins a supported API version in
  `config` and refuses to run against a mismatched major version. No generated
  contract artifact yet — [ADR-0008](docs/adr/0008-api-contract-artifact.md) is open.

## 10. Storage rules

- Default backend: **SQLite via `op-sqlite`**, selected by `makeRepositories()`
  in `App.tsx`. In EPIC-1 it is the **authoritative local store**; once the
  server is integrated it becomes a disposable read-through cache
  ([ADR-0011](docs/adr/0011-local-allowance-epic.md)). Tokens use
  `expo-secure-store`, never SQLite.
- **Atomic writes** ([ADR-0004](docs/adr/0004-sqlite-local-cache.md)): each cache
  mutation runs in one SQLite transaction; a failed transaction leaves no
  partial row; after integration the server write is the source of truth and
  the cache reconciles afterwards.
- Schema lives once in `src/data/sqlite/schema.ts` and feeds all repositories —
  MUST stay in lockstep; schema version bumps require a migration + ADR.
- Backups = **N/A in-repo — during EPIC-1 the OS backs up app data; after server
  integration the cache is disposable and the server owns backups**. A full
  resync remains available. Runbook in README.

## 11. Security rules

Checklist for every new / changed surface:

- [ ] Authenticated (N/A in EPIC-1 — local-only, parent-only, no login; JWT
      applies once the server is integrated)
- [ ] Input validated (deny unknown fields + domain validation)
- [ ] Rate-limited (N/A — the client is not a server; use client-side backoff;
      the server enforces limits)
- [ ] Audited (N/A — no client-side audit log; the server records mutations)
- [ ] Error mapping picks a safe detail per error kind (no paths/SQL/stacks)
- [ ] Transport applies (N/A in EPIC-1 — no network; HTTPS/TLS 1.2+ and pinning
      deferred — ADR-0010 — apply once online)

Key/secret handling: no secrets in source or git; in EPIC-1 there are no tokens
or secrets at all; later, refresh tokens go only to `expo-secure-store`, `.env`
files are gitignored, and EAS Secrets hold CI values.

## 12. Testing policy (TDD)

**Red → green → refactor, in one PR.**

| Layer | Location | What |
|---|---|---|
| Domain | `src/domain/**/*.test.ts` | Entities, invariants, status graph, money math — pure, no I/O mocks |
| Application | `src/application/**/*.test.ts` | Use-cases with in-memory fake repositories |
| Data | `src/data/**/*.test.ts` | Mappers + API/SQLite adapters against fakes |
| Presentation | `src/presentation/**/*.test.tsx` | React Native Testing Library: one screen behaviour per test |
| Contract | `__tests__/repository.contract.test.ts` | Same suite runs against fake + SQLite repositories |

- Determinism: inject `clock`; no real network, no real device storage in unit
  tests; `Date.now` and crypto are behind seams.
- Coverage targets (locked, §16): **≥80% lines/statements overall**, no
  regression; **domain ≥95% branches**.

## 13. Code style

- JSDoc on every exported domain/application symbol; examples must typecheck.
- `Result<T,E>` / `AppError` instead of thrown control-flow across layers; no
  catch-all that rethrows raw errors across a boundary.
- No `any`, no `@ts-ignore`, no non-null `!` outside tests; use discriminated
  unions and exhaustive `switch` with a `never` check.
- Directory modules use an `index.ts` façade + sibling submodules; never a
  barrel grab-bag; one primary type per file.
- **Edits:** apply file changes through the editor tool, never shell heredocs or
  `echo`/`printf` — that is the fragile path.
- **Dependencies:** every addition needs a one-paragraph PR justification
  (what it replaces, maintenance status, size). Baseline set: React 18, React
  Native 0.76, Expo SDK 52, TypeScript 5.6, React Navigation 7, TanStack Query
  5, zustand 5, op-sqlite, expo-secure-store, Jest + RNTL, ESLint, Prettier.

## 14. Changelog / versioning

`CHANGELOG.md` records **Keep a Changelog** format with dated
`## [X.Y.Z] - YYYY-MM-DD` sections; versions follow
[SemVer](https://semver.org/) and MUST match `package.json` `version` and
`app.json` `version`.

Rules:

- Every user-visible change is released in the **same PR**; bump `package.json` +
  `app.json`, create an annotated tag `vX.Y.Z`.
- App releases use SemVer; API compatibility is tracked separately in `config`
  (`supportedApiMajor`).
- Never rewrite dated sections; corrections get a new dated section.
- Pure refactors / test-only / doc-internal changes need no entry — say so in
  the PR description.

## 15. Definition of Done (every PR)

- [ ] New / changed behavior covered by tests **written first**
- [ ] `typecheck`, `lint`, `format:check`, `test:coverage`, `build` all green
- [ ] Coverage targets not regressed (§12)
- [ ] Public API documented; docs warning-free
- [ ] Interface changed ⇒ contract/version notes updated (ADR-0008 when locked)
- [ ] §11 security checklist applied to new / changed surfaces
- [ ] Contract / standard changed ⇒ AGENTS.md + README + ADR in same PR
- [ ] `CHANGELOG.md` entry added per §14 — or PR says why not
- [ ] Lockfile committed; dependency additions justified (§13)

## 16. Decision register

Process: discuss → **ADR** in `docs/adr/` (numbered, short) → update this file
(and README where user-visible) → implement test-first. Status: locked, open,
deferred, out of scope. Delivery order lives in `TASKS.md` / issues, not here.

| # | Decision | Default / outcome | Status |
|---|---|---|---|
| ADR-0001 | Layer layout | Clean layered, one-way, domain pure | locked |
| ADR-0002 | Stack | React Native + TS on Expo; pnpm | locked |
| ADR-0003 | Interface / auth | Mobile UI over REST/HTTPS + JWT in secure store | locked (EPIC-1 exempt) |
| ADR-0004 | Storage | op-sqlite disposable cache; atomic transactions | locked (authoritative in EPIC-1) |
| ADR-0005 | Standards profile | BCP14, SemVer, ISO4217, RFC3339, JWT binding; RFC9110 reference | locked |
| ADR-0006 | Quality policy | TDD, strict TS, ESLint/Prettier, ≥80% coverage | locked |
| ADR-0007 | Config / deploy | Env via app.config.ts; EAS Build for iOS/Android | locked |
| ADR-0008 | API contract artifact | Generated OpenAPI client types from server | open |
| ADR-0009 | Offline write queue + conflict UX | Server-authoritative resync on 412 | deferred |
| ADR-0010 | Certificate pinning | Defer until production release | deferred |
| ADR-0011 | First EPIC — local allowance tracker | Parent-only on-device; whole-period accrual; direct payouts; no auth | locked (EPIC-1) |
