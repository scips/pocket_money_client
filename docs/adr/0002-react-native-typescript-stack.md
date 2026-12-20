# ADR-0002: React Native + TypeScript on Expo

- Status: locked
- Date: 2026-12-20

## Context

The client is a family-facing mobile app for iOS and Android, built by one
small team that wants a single codebase and fast iteration.

## Decision

Use React Native 0.76+ on Expo SDK 52+, TypeScript 5.6+ in strict mode, pnpm,
React Navigation 7, TanStack Query 5 for server state, zustand 5 for local UI
state, and Jest + React Native Testing Library. Target iOS and Android.

## Consequences

- One codebase and one toolchain; EAS Build handles binaries.
- Expo's native-module boundary constrains some libraries; additions need the
  justification in AGENTS.md §13.

Back to [AGENTS.md §16](../../AGENTS.md#16-decision-register) · delivery:
[TASKS.md](../../TASKS.md) G1.
