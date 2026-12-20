# Architecture

Descriptive companion to [AGENTS.md](AGENTS.md). Division of labour:
**AGENTS.md is prescriptive** (binding rules), **this file is descriptive**
(how the pieces fit together), **README.md is for operators** (install & use),
**TASKS.md holds status**. Where this file and AGENTS.md disagree, AGENTS.md
wins; changing a diagram here requires the AGENTS.md / ADR update that
justifies it. Diagrams are intentionally **light** — a mental model, not a spec.

## System overview

`pocket_money_client` is one node in a two-repo system. It is the family-facing
mobile app; `pocket_money_server` owns all domain data and enforces the rules
once sync exists. The app keeps a disposable SQLite read-through cache so
screens render instantly, then reconciles with the server. During EPIC-1 the
on-device store is authoritative instead
([ADR-0011](docs/adr/0011-local-allowance-epic.md)). Configuration is injected
at build time from env / EAS Secrets when needed.

```mermaid
flowchart LR
    Family["Parents &amp; children"] --> App["pocket_money_client<br/>React Native UI"]
    App -->|"REST/HTTPS + JWT"| Server["pocket_money_server<br/>source of truth"]
    App --> Cache[("SQLite cache<br/>disposable")]
    Server --> DB[("Server database")]
    Env["Env config / EAS Secrets"] --> App
```

## EPIC-1: local-only shape

The first EPIC has no server edge at all: a parent defines allowances and
records payouts entirely on-device. This is scoped by
[ADR-0011](docs/adr/0011-local-allowance-epic.md); binding rules stay in
[AGENTS.md](AGENTS.md).

```mermaid
flowchart LR
    Parent["Parent"] --> UI["Allowance screens"]
    UI --> UC["Allowance use-cases<br/>accrual + payout"]
    UC --> Repo["Repository interface"]
    Repo --> SQLite[("On-device SQLite<br/>authoritative in EPIC-1")]
    Clock["Injected clock"] --> UC
```

## Module / layer dependencies

Strictly one-way, per [AGENTS.md §6](AGENTS.md#6-architecture-rules):

```mermaid
flowchart TD
    P["presentation"] --> A["application"]
    A --> D["domain"]
    DA["data"] -->|"implements interfaces"| D
    C["config"] --> D
    S["shared"] --> D
    P -.->|"inject at App.tsx"| DA
```

File layout (`index.ts` façade + sibling submodules): see the repository map in
[AGENTS.md §3](AGENTS.md#3-repository-map). `domain` has no I/O and no React
Native imports; `data` is the only adapter that touches the network or SQLite.

## A chore approval's life

```mermaid
sequenceDiagram
    actor Parent
    participant UI as ChoreScreen
    participant UC as ApproveChore use-case
    participant Repo as ChoreRepository
    participant API as REST client
    participant Srv as pocket_money_server
    Parent->>UI: tap Approve
    UI->>UC: approveChore(id, version)
    UC->>UC: validate transition + parent scope
    UC->>Repo: save(chore)
    Repo->>API: PATCH /v1/chores/:id (If-Match)
    API->>Srv: HTTPS + Bearer JWT
    Srv-->>API: 200 + updated chore/version
    API-->>Repo: mapped entity
    Repo->>Repo: SQLite transaction (atomic cache write)
    Repo-->>UC: Ok(chore)
    UC-->>UI: invalidate query -> re-render
    UI-->>Parent: "Approved" + reward queued
```

## Storage

The cache is a read-through projection of server data; it is never
authoritative once sync exists. Tokens bypass SQLite entirely and live in the
OS-secure store. Mutations go server-first, then reconcile the cache in one
transaction. In EPIC-1, no server exists: SQLite is the authoritative store
and all accrual/payout math is pure and clock-injected.

```mermaid
flowchart LR
    Q["TanStack Query cache"] --> Repo["Repository interface"]
    Repo --> API["REST adapter"]
    Repo --> SQLite["SQLite adapter"]
    API --> Srv["Server"]
    SQLite --> DB[("local cache")]
    Token["expo-secure-store"] --> API
```

The same `__tests__/repository.contract.test.ts` suite runs against **every**
backend — that contract is what keeps the backend switch safe
([AGENTS.md §12](AGENTS.md#12-testing-policy-tdd)).

## Deployment shape

- EPIC-1: on-device only; no server, no ports, no login. The OS backs up app
  data.
- After server integration: iOS and Android binaries built by EAS Build, values
  injected via `app.config.ts` from env / EAS Secrets; no server process in this
  repo, no ports, and no in-repo backups — the cache is disposable and the
  server owns backups.
- External inputs: `pocket_money_server` REST API, the EAS Update channel, and
  push-notification tokens (deferred).
- Observability: client-side error mapping only; no PII, tokens, or raw server
  messages in logs or telemetry.
