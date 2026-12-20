# ADR-0003: Mobile UI over REST/HTTPS with JWT

- Status: locked
- Scope: EPIC-1 is local-only; network/auth behaviour is deferred to a later
  EPIC by [ADR-0011](0011-local-allowance-epic.md).
- Date: 2026-12-20

## Context

`pocket_money_server` already exposes an HTTP API. The app is the only client
surface; there is no need for a public library or CLI from this repo.

## Decision

Expose screens only. Talk to the server with `GET`/`POST`/`PATCH` JSON over
HTTPS, URL-prefixed `/v1`. Authenticate with a Bearer JWT: access token in
memory, refresh token in `expo-secure-store`, single-flight refresh on 401.
Send `If-Match` on mutations; map 412 to the `conflict` error kind.

## Consequences

- Auth and error mapping are shared concerns in `data/api` and `shared`.
- No generated contract artifact yet (see ADR-0008); version mismatches are
  blocked at startup via `supportedApiMajor`.

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · delivery:
[TASKS.md](../../TASKS.md) G2.
