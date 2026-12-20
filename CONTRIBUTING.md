# Contributing

Thanks for helping build `pocket_money_client`.

## Read these first

- [AGENTS.md](AGENTS.md) — binding rules for agents and humans; wins on conflict.
- [ARCHITECTURE.md](ARCHITECTURE.md) — how the layers and data flow fit together.
- [TASKS.md](TASKS.md) — the only implementation status and delivery groups.
- [CHANGELOG.md](CHANGELOG.md) — released changes and versioning.

## Workflow

1. Pick an item from [TASKS.md](TASKS.md). Do not add status notes to AGENTS.md
   or README.md.
2. Start the session with `pnpm check:base` and record the baseline.
3. Work test-first (red → green → refactor) per
   [AGENTS.md §12](AGENTS.md#12-testing-policy-tdd).
4. Run `pnpm ci:local` before opening a PR. All gates in
   [AGENTS.md §5](AGENTS.md#5-commands) must pass.
5. Satisfy the Definition of Done in
   [AGENTS.md §15](AGENTS.md#15-definition-of-done-every-pr), add a
   [CHANGELOG.md](CHANGELOG.md) entry (or say why not), and tick the TASKS item.
6. End the session with `pnpm check:base` again and report the diff.

## Decisions

Discuss first, then write a numbered ADR in `docs/adr/`, update
[AGENTS.md §16](AGENTS.md#16-decision-register) and README.md if user-visible,
and only then implement — test-first. "Change it once, then link to it."

## Dependencies

Every new dependency needs a one-paragraph PR justification: what it replaces,
its maintenance status, and its size. See
[AGENTS.md §13](AGENTS.md#13-code-style).

## License

By contributing you agree that your contributions are licensed under the
[MIT License](LICENSE).
