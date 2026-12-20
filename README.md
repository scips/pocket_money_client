# pocket_money_client

**pocket_money_client** is a React Native mobile app for families to track
allowance and chores. The first EPIC is a **parent-only app that runs entirely
on-device**: define an allowance per child, watch it accrue weekly or monthly
from its start date, and record payouts that reduce the accumulated balance. No
server, account, or login is needed yet
([ADR-0011](docs/adr/0011-local-allowance-epic.md)). Server sync is planned for
a later EPIC.

## Why

Allowance and chores are easier to manage when the whole family can see the same
state. The local EPIC gives a parent a self-contained way to track what has
accrued and what has already been handed out; sync between devices can be added
later without changing the allowance rules.

## Features

- Parent-only allowance tracker: weekly or monthly accrual from a start date
- Accumulated balance = accrued installments − payouts, recalculated as of today
- On-device storage: no server, no login, works offline
- Chore tracking and online sync: planned for later EPICs

## Quickstart (five minutes)

Prerequisites: Node 20 LTS, pnpm, Xcode (iOS) or Android Studio with JDK 17,
and Expo Go or a simulator/emulator. **No server is needed for EPIC-1.**

```bash
git clone <your-fork-url> pocket_money_client && cd pocket_money_client
pnpm install
cp .env.example .env          # optional in EPIC-1; needed once online
pnpm start                    # scan QR with Expo Go, or press i / a
```

The app opens straight into the parent view — no login. Add a child, define an
allowance (amount, currency, weekly/monthly cadence, start date), then record a
payout against the accumulated balance.

The runnable app skeleton and EPIC-1 are delivered in [TASKS.md](TASKS.md) G1–G2;
this repository currently contains the documentation skeleton from the
bootstrap.

## Installation

### Prerequisites

- Node 20 LTS + pnpm
- Expo CLI (via `pnpm dlx expo`) and EAS CLI for builds
- Xcode 16+ / Android Studio with JDK 17

### Build & setup

```bash
pnpm install
pnpm build          # Expo export
pnpm start          # dev server
```

### Configuration

| Variable | Default | Purpose |
|---|---|---|
| `EXPO_PUBLIC_API_BASE_URL` | `https://localhost:3000/v1` | Base URL of `pocket_money_server` |
| `EXPO_PUBLIC_API_VERSION` | `1` | Supported API major; mismatch blocks startup |
| `EXPO_PUBLIC_ENV` | `dev` | `dev` / `staging` / `prod`; selects EAS profile |

In EPIC-1 none of these are needed — the app is local-only. Configuration is
read in `app.config.ts` and exposed through `src/config`; it applies when server
integration lands ([ADR-0011](docs/adr/0011-local-allowance-epic.md)).

`EXPO_PUBLIC_*` values are bundled into the app and are **public** — never put a
secret in them.

## Usage / API

The only surface is the mobile UI. In EPIC-1 it talks only to the on-device
store; the REST flows below apply when server integration lands.

| Local flow | What happens |
|---|---|
| Add a child | Parent enters a name; stored locally |
| Define allowance | Amount, currency, cadence (weekly/monthly), start date |
| View balance | Accrued installments since start date − payouts, as of today |
| Record payout | Parent enters amount; rejected if it exceeds available balance |

### Online flows (later EPIC)

| Flow | Method / path | Notes |
|---|---|---|
| Sign in | `POST /v1/auth/login` | Access token in memory; refresh token in secure store |
| List chores | `GET /v1/chores` | Filtered by family/child |
| Claim chore | `PATCH /v1/chores/:id` | `If-Match` with current version |
| Approve chore | `PATCH /v1/chores/:id` | Parent scope required |
| List allowances | `GET /v1/children/:id/allowances` | One active per child |
| Balance | `GET /v1/children/:id/ledger` | Derived from entries |

```text
Child:  open ──claim──▶ claimed ──parent approves──▶ approved ──pay──▶ paid
Parent: sets allowance (weekly/monthly) → server schedules next pay date
```

Advanced topics: navigation structure and the request lifecycle are in
[ARCHITECTURE.md](ARCHITECTURE.md).

## Data model

`ChildProfile`, `Allowance`, `Payout`, `Chore`, and append-only `LedgerEntry`.
Allowance accrues in whole weekly/monthly periods from its start date;
available balance = accrued − payouts, and payouts are append-only. Amounts are
integer minor units with ISO 4217 codes. Binding rules:
[AGENTS.md §7](AGENTS.md#7-data-model-binding).

## Storage and backup

In EPIC-1 the on-device SQLite store (`op-sqlite`) is the **authoritative** home
for children, allowances, and payouts; OS app backup covers it and no in-repo
backup runbook exists. After server integration it becomes a disposable cache
rebuildable with "Resync". Binding rules:
[AGENTS.md §10](AGENTS.md#10-storage-rules).

## Security

EPIC-1 is local-only: no tokens, no network, no login — still validate inputs,
reject overdrafts, and keep errors safe. HTTPS/JWT rules apply once online.
Binding checklist: [AGENTS.md §11](AGENTS.md#11-security-rules).

## Development

Binding rules: [AGENTS.md](AGENTS.md) · diagrams:
[ARCHITECTURE.md](ARCHITECTURE.md) · status: [TASKS.md](TASKS.md) ·
contribution process: [CONTRIBUTING.md](CONTRIBUTING.md).

```bash
pnpm test              # all tests
pnpm test:coverage     # ≥80% lines/statements
pnpm lint && pnpm format:check
pnpm typecheck         # tsc --noEmit
pnpm ci:local          # local CI mirror
```

Run `pnpm check:base` at the start and end of an agent session and report the
diff.

## Releases

Versions follow SemVer and match `package.json` / `app.json`; each release has
an annotated `vX.Y.Z` tag and a dated section in
[CHANGELOG.md](CHANGELOG.md). Current release: **unreleased (v0.1.0 planned)**.

## License

MIT — see [LICENSE](LICENSE) ([ADR-0005](docs/adr/0005-standards-profile.md)).
