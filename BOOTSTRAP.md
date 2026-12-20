# Project Docs Bootstrap — reusable agent guideline

This is an **agent-facing instruction file**. It turns a short conversation into
a complete, internally-consistent documentation skeleton for *any* new project.

The structure is distilled from the `planner-server` repository, where four
markdown files each have one job and cross-link to the others instead of
duplicating content.

---

## 0. How to use

Copy this file into a new project (or paste it into the agent chat) and say:

> Follow `BOOTSTRAP.md`. Interview me briefly using §1, then generate
> `AGENTS.md`, `ARCHITECTURE.md`, `TASKS.md` and `README.md` from §4.

Two modes:

- **Quick mode** — the user answers the whole questionnaire in one message
  (use the fill-in block in §1.2). Generate all four files immediately.
- **Guided mode** — ask the questions in two or three short batches, always
  *proposing a default* so the user only has to confirm or correct. Never ask
  more than ~10 questions in total.

Rules for the exchange:

1. Ask about **outcome, not implementation details first** (purpose → stack →
   architecture → tasks). Propose defaults aggressively.
2. After the interview, **echo back a one-paragraph summary** and the chosen
   defaults before writing files. If the user does not object, proceed.
3. Resolve every `{{PLACEHOLDER}}`. If the user truly has not decided, write a
   *concrete proposed default* and mark it `open` in the decision register —
   never leave a raw placeholder or a bare `TODO` in the output.
4. Sections that do not apply (e.g. no HTTP API, no database) are replaced
   with `N/A — <one-line reason>` rather than silently dropped, so the outline
   stays comparable across projects.

---

## 1. The exchange (interview)

### 1.1 Question set

Ask these. The "Feeds" column tells the agent which file each answer lands in.

| # | Question (ask / propose default) | Feeds | Default if the user says "you decide" |
|---|---|---|---|
| Q1 | Project name, one-sentence purpose, and who consumes it? Is there a UI/front-end **in this repo**? | all | derive name from folder; state consumer explicitly; assume no in-repo UI |
| Q2 | Which **technology**? language + version, runtime/compiler, package manager, framework, 3–5 key libraries, target platform. | AGENTS §4, README | one mainstream stack; pin versions |
| Q3 | Which **architecture**? layers/modules, the one-way dependency direction, what must stay pure/leaf, entrypoints (lib/bin/service), file-layout convention. | AGENTS §3/§6, ARCHITECTURE | layered: `entrypoint → interface → domain`, `domain` pure, `config` leaf |
| Q4 | Core domain/data model: entities, key fields, invariants, lifecycle or state graph. | AGENTS §7, README | 1 entity with id + name + timestamps |
| Q5 | **Interfaces**: CLI / library / HTTP API / gRPC / events? Style and versioning, auth, whether a generated contract artifact exists. | AGENTS §9, README | library + CLI; no network |
| Q6 | **Storage**: engine, where the schema lives, write/atomicity strategy, backup/restore. | AGENTS §10, ARCHITECTURE, README | in-memory + single file, atomic rewrite |
| Q7 | **Quality & constraints**: test strategy (TDD?), coverage targets, lint/format, doc warnings, license, ADRs, CI gates, security checklist. | AGENTS §2/§11–§15 | TDD; test-first; warn-free docs; one license; ADRs for decisions |
| Q8 | **Main tasks**: 3–6 delivery groups/milestones in order, any decisions still open, whether to pause for approval between groups. | TASKS | 4 groups, ⏸ checkpoint after each |
| Q9 | **Configuration & deployment**: env vars, config files, container/systemd, ports, backup runbook. | README, AGENTS §5 | env-based config, one binary, file backups |
| Q10 | Anything binding we should encode (no `unsafe`, file-size cap, commit/tag ceremony, key naming, hidden constraints). | AGENTS §2/§13/§14 | small files, no panics in lib, SemVer tags |

### 1.2 One-shot answer block (quick mode)

The user can paste this filled in instead of answering one-by-one:

```text
PROJECT:        <name> — <one sentence>; consumers: <...>; in-repo UI: yes/no
TECHNOLOGY:     <language + version; runtime; package manager; framework; key libs; platform>
ARCHITECTURE:   <layers/modules; dependency direction; purity/leaf rules; entrypoints; layout>
DOMAIN:         <entities, fields, invariants, lifecycle/state graph>
INTERFACES:     <CLI/library/HTTP/gRPC/events; style; versioning; auth; contract artifact?>
STORAGE:        <engine; schema location; write strategy; backup/restore>
QUALITY:        <TDD?; coverage targets; lint/format; docs; license; ADRs; CI gates; security>
TASKS:          <3–6 groups in order; open decisions; pause between groups?>
CONFIG/DEPLOY:  <env vars; config files; container/systemd; ports; backups>
CONSTRAINTS:    <no unsafe; file-size cap; commit/tag ceremony; naming; other>
```

### 1.3 Echo-back (before generating)

```text
Project: {{PROJECT_NAME}} — {{ONE_LINE_PURPOSE}}
Stack:   {{TECHNOLOGY_SUMMARY}}
Shape:   {{ARCHITECTURE_SUMMARY}} ({{ENTRYPOINTS}})
Surface: {{INTERFACES_SUMMARY}}; storage: {{STORAGE_SUMMARY}}
Delivery: {{GROUP_COUNT}} groups, {{CHECKPOINT_POLICY}}
Open decisions to record in the register: {{OPEN_DECISIONS}}
```

---

## 2. Generation contract — division of labour

The four files must not say the same thing twice. Each owns one concern and
links to the others for the rest.

| File | Audience | Voice | Owns (write here) | Must NOT contain |
|---|---|---|---|---|
| **AGENTS.md** | AI coding agents (humans welcome) | **Prescriptive** — rules, MUST/SHOULD/MAY | direction, module map, one-way deps, binding standards, security checklist, decision register | implementation *status*, operator how-to, long diagrams, release history |
| **ARCHITECTURE.md** | humans (developers) | **Descriptive** — "how the pieces fit" | light Mermaid diagrams, mental model, request/flow walkthrough, deployment shape | new rules (link to AGENTS), status checklists, install steps |
| **TASKS.md** | maintainer + agent | **Operational** — checkboxes & checkpoints | the *only* implementation status, delivery groups, ⏸ checkpoints, test/gate protocol, decisions-needed-by table | restated rules or status in other files |
| **README.md** | operators / users | **Task-oriented** — "how to run & use" | purpose, features, quickstart, install, config, usage/API, backup, dev commands | binding rules (link), status, decision rationale (link to ADR) |

Precedence: **cited standards > AGENTS.md > convenience**. Where
`ARCHITECTURE.md` or `README.md` disagrees with `AGENTS.md`, **AGENTS.md wins**.

Cross-link map (emit these links in every generated set):

```text
AGENTS.md        → README (human context), ARCHITECTURE (diagrams), TASKS (status), docs/adr/* (decisions), CHANGELOG (version)
ARCHITECTURE.md  → AGENTS (binding rules)  "AGENTS.md wins on conflict"
TASKS.md         → AGENTS (rules/decisions), README (operator context)
README.md        → AGENTS (rules), ARCHITECTURE (diagrams), TASKS (status), CHANGELOG, CONTRIBUTING
```

Rule of thumb: **change it once, then link to it.** Adding a decision means
ADR → AGENTS §16 → (README if user-visible) → implement test-first. Progress
never gets written anywhere but `TASKS.md`.

---

## 3. Shared authoring rules

- Use BCP 14 keywords: **MUST / MUST NOT / SHOULD / MAY**, stated once in
  AGENTS.md (RFC 2119 / RFC 8174).
- Every `{{PLACEHOLDER}}` must be resolved; leftover placeholders or bare
  `TODO`s are a defect. Mark genuine unknowns as `open` in AGENTS §16 and
  "needed by" in TASKS.
- Keep files small and scannable: numbered sections, tables over prose, one
  primary concern per section/file. Long material goes to an ADR or sub-doc.
- Cite standards/ADRs inline (`[ADR-0001](docs/adr/0001-….md)`), don't
  paraphrase them away.
- Cross-links use in-page anchors (`AGENTS.md#6-architecture-rules`).
- Language-neutral: replace Rust-specific notions in the templates with the
  project's idioms (e.g. "domain is pure: no I/O / no framework types" holds for
  any language; `thiserror` → the project's error type).
- Diagrams in ARCHITECTURE.md are **light mental models**, not specs — keep
  each under ~15 nodes.

---

## 4. Templates

Copy each subsection into the correspondingly named file and resolve all
placeholders. HTML comments are instructions for the agent — remove them in
the final output (or convert them into the `N/A — reason` note).

### 4.1 AGENTS.md

````markdown
# AGENTS.md

Binding instructions for AI coding agents working in this repository
(humans welcome too). Precedence: **cited standards > this file > convenience**.
[README](README.md) carries human/operator context; this file carries the rules;
[ARCHITECTURE.md](ARCHITECTURE.md) carries diagrams; [TASKS.md](TASKS.md) is the
single source of truth for status. Do not duplicate status here.

## 1. Project

`{{PROJECT_NAME}}` is {{ONE_LINE_PURPOSE}}. Consumers: {{CONSUMERS}}.
{{IN_REPO_UI_NOTE}}
This file states direction and rules only: module layout (§3), one-way
dependencies (§6), binding standards (§8), decisions (§16). Release history and
current version live in `CHANGELOG.md`; delivery status lives in `TASKS.md`.

## 2. Non-negotiables

<!-- Adapt this list to Q7/Q10; keep it short and testable. -->
1. **Test-driven development.** For every new behavior and bug fix: failing
   test first, then minimal code to pass, then refactor; both in the same PR.
2. **Standards first.** §8 are normative; deviation needs an ADR + this file.
3. **Security is a feature.** {{SECURITY_NON_NEGOTIABLE}}
4. **Documentation lives with the code.** {{DOC_RULE}}
5. **{{LANGUAGE_CONSTRAINTS}}** (e.g. no `unsafe`, no panics in library code —
   return `Result`; `expect` only in one-time init with an invariant message).
6. **Small files.** One primary type/concern per file; aim ≤ {{FILE_LINE_CAP}}
   lines; split grab-bags.
7. **Session hygiene.** Start: `{{BASELINE_CMD}}` as baseline; end: re-run and
   diff to report exactly which files changed.

## 3. Repository map

```
{{PROJECT_NAME}}/
├── {{MANIFEST_FILE}}            {{MANIFEST_NOTE}}
├── AGENTS.md  README.md  ARCHITECTURE.md  TASKS.md  CHANGELOG.md
├── {{ENTRYPOINT_FILES}}
├── {{LAYER_A}}/                 {{LAYER_A_NOTE}}
│   └── {{FILES_A}}
├── {{LAYER_B}}/                 {{LAYER_B_NOTE}}
├── {{CONFIG_DIR_OR_FILE}}       {{CONFIG_NOTE}}
├── {{CONTRACT_DIR}}             {{CONTRACT_NOTE}}
├── {{DECISIONS_DIR}}            ADR-0001-….md, one decision per file
├── {{SCRIPT_DIR}}               {{SCRIPT_NOTE}}
└── {{TEST_DIR}}                 {{TEST_NOTE}}
```

**Dependency rule (strictly one-way):** {{DEPENDENCY_GRAPH}}. No module may
`use` a module that (transitively) depends on it — **no cycles**. Within one
package this is a **review-enforced convention** (the compiler does not check
intra-package module dependencies); flag violations in review, split into
packages via ADR if discipline breaks down.

## 4. Toolchain

- {{LANGUAGE}} **{{VERSION}}**, pinned in `{{TOOLCHAIN_FILE}}`.
- Idioms expected: {{LANGUAGE_IDIOMS}}.
- Style: {{FORMATTER}} defaults; {{LINTER}} with `{{LINT_FLAGS}}`.

## 5. Commands

| Task | Command |
|---|---|
| Build | {{BUILD_CMD}} |
| Run | {{RUN_CMD}} |
| All tests | {{TEST_CMD}} |
| One test / module | {{TEST_ONE_CMD}} |
| Lint | {{LINT_CMD}} |
| Format | {{FMT_CMD}} |
| Docs | {{DOC_CMD}} |
| Coverage | {{COV_CMD}} |
| Regenerate contract | {{CONTRACT_CMD}} |
| Integrity snapshot | {{BASELINE_CMD}} |
| Local CI mirror | {{CI_LOCAL_CMD}} |

CI gates — ALL must pass before merge: {{CI_GATES}}. Provider: {{CI_PROVIDER}}.

## 6. Architecture rules

- **Layout (settled)** ([ADR-0001]({{ADR_DIR}}/0001-….md)): {{LAYOUT_RULE}}.
- **{{PURE_LAYER}} is pure.** {{PURE_RULE}}
- **Storage is a trait/interface** — {{STORAGE_INTERFACE}}:
  ```{{CODE_FENCE}}
  {{INTERFACE_SIGNATURE}}
  ```
  Backends are selected at composition time in `{{COMPOSITION_FILE}}` —
  no backend logic in the interface layer.
- **{{LEAF_LAYER}} is a leaf.** {{LEAF_RULE}}
- **Errors:** {{ERROR_RULE}}; map every error kind to a safe client error —
  raw driver messages MUST NOT reach clients.
- **Time:** UTC everywhere; serialize as RFC 3339 with `Z`; clock behind one
  injectable seam so tests can fake "now".

## 7. Data model (binding)

<!-- CONDITIONAL: replace with N/A if there is no persisted domain model. -->
{{ENTITY_FIELDS_TABLE}}
Normative invariants:
{{DOMAIN_INVARIANTS}}
{{LIFECYCLE_GRAPH}}
- `version` increments on every stored mutation; `ETag` derives deterministically
  from `version`.

## 8. Standards (normative)

<!-- CONDITIONAL: BCP 14 keywords as defined in §2. Link the human summary in README. -->
| Standard | Reference | Rule in this repo |
|---|---|---|
{{STANDARDS_ROWS}}

The binding/reference status of each row is defined by
[ADR-00NN]({{ADR_DIR}}/00nn-standards-profile.md): {{STANDARDS_PROFILE}}.

## 9. Interface / API contract (rules)

<!-- CONDITIONAL: N/A for a pure CLI/library; keep the error/versioning rules if any surface exists. -->
{{ROUTES_OR_COMMANDS}}
- {{AUTH_RULE}}
- {{CONCURRENCY_RULE}} (e.g. `If-Match` → 400 absent / 412 mismatch)
- {{VALIDATION_RULE}}; unknown fields/params → {{BAD_INPUT_STATUS}} (never ignored)
- All error bodies are safe and uniform; 5xx details generic, specifics to logs.
- Versioning: {{VERSIONING_RULE}}.

## 10. Storage rules

<!-- CONDITIONAL: N/A if stateless. -->
- Default backend: {{DEFAULT_BACKEND}}. Selected by {{BACKEND_SELECTOR}}.
- **Atomic writes** ([ADR-0007]({{ADR_DIR}}/0007-….md)): {{ATOMIC_WRITE_RULE}}.
- Schema lives once in `{{SCHEMA_FILE}}` and feeds all backends — MUST stay in
  lockstep.
- Backups = {{BACKUP_RULE}}; runbook in README.

## 11. Security rules

Checklist for every new / changed surface:
- [ ] Authenticated ({{AUTH_MECHANISM}}; scopes {{SCOPES}})
- [ ] Input validated (deny unknown fields + domain validation)
- [ ] Rate-limited ({{RATE_LIMIT}})
- [ ] Audited ({{AUDIT_FIELDS}}; **no** secrets / free text)
- [ ] Error mapping picks a safe detail per error kind (no paths/SQL/stacks)
- [ ] Transport applies ({{TLS_RULE}})

Key/secret handling: {{SECRET_HANDLING}}.

## 12. Testing policy (TDD)

**Red → green → refactor, in one PR.**

| Layer | Location | What |
|---|---|---|
{{TEST_LAYERS}}
- Determinism: {{DETERMINISM_RULE}}.
- Coverage targets (locked, §16): {{COVERAGE_TARGETS}}.

## 13. Code style

- {{DOC_STYLE}} (docs on every public item; examples compile)
- {{ERROR_STYLE}}; no `Box<dyn Error>` across boundaries
- {{LANGUAGE_STYLE_RULES}}
- Directory modules use the modern layout: `foo` façade + `foo/` submodules,
  never legacy `mod.rs` (if applicable); one primary type per file.
- **Edits:** apply file changes through the editor tool, never shell heredocs or
  `echo`/`printf` — that is the fragile path.
- **Dependencies:** every addition needs a one-paragraph PR justification
  (what it replaces, maintenance status, size). Baseline set: {{BASELINE_DEPS}}.

## 14. Changelog / versioning

`CHANGELOG.md` records {{CHANGELOG_LAYOUT}}; versions follow
[SemVer](https://semver.org/) and MUST match `{{VERSION_FILE}}`.

Rules:
- Every user-visible change is released in the **same PR**; bump
  `{{VERSION_FILE}}` and create an annotated tag `vX.Y.Z`.
- {{VERSIONING_SCHEME}}
- Never rewrite dated sections; corrections get a new dated section.
- Pure refactors / test-only / doc-internal changes need no entry — say so in
  the PR description.

## 15. Definition of Done (every PR)

- [ ] New / changed behavior covered by tests **written first**
- [ ] {{GATES_SHORT}} all green
- [ ] Coverage targets not regressed
- [ ] Public API documented; docs warning-free
- [ ] Interface changed ⇒ `{{CONTRACT_DIR}}` regenerated (no drift)
- [ ] §11 security checklist applied to new / changed surfaces
- [ ] Contract / standard changed ⇒ AGENTS.md + README + ADR in same PR
- [ ] `CHANGELOG.md` entry added per §14 — or PR says why not
- [ ] Lockfile committed; dependency additions justified (§13)

## 16. Decision register

Process: discuss → **ADR** in `{{ADR_DIR}}` (numbered, short) → update this
file (and README where user-visible) → implement test-first. Status: locked,
open, deferred, out of scope. Delivery order lives in `TASKS.md` / issues,
not here.

| # | Decision | Default / outcome | Status |
|---|---|---|---|
{{DECISION_ROWS}}
````

### 4.2 ARCHITECTURE.md

````markdown
# Architecture

Descriptive companion to [AGENTS.md](AGENTS.md). Division of labour:
**AGENTS.md is prescriptive** (binding rules), **this file is descriptive**
(how the pieces fit together), **README.md is for operators** (install & use),
**TASKS.md holds status**. Where this file and AGENTS.md disagree, AGENTS.md
wins; changing a diagram here requires the AGENTS.md / ADR update that
justifies it. Diagrams are intentionally **light** — a mental model, not a spec.

## System overview

{{SYSTEM_OVERVIEW_TEXT}}

```mermaid
flowchart LR
    {{OVERVIEW_NODES_AND_EDGES}}
```

## Module / layer dependencies

Strictly one-way, per [AGENTS.md §6](AGENTS.md#6-architecture-rules):

```mermaid
flowchart TD
    {{DEPENDENCY_NODES_AND_EDGES}}
```

File layout (`foo` façade + `foo/` submodules, no `mod.rs`): see the repository
map in [AGENTS.md §3](AGENTS.md#3-repository-map).

## A {{PRIMARY_OPERATION}}'s life

```mermaid
sequenceDiagram
    {{SEQUENCE_PARTICIPANTS_AND_MESSAGES}}
```

## Storage

<!-- CONDITIONAL: N/A if stateless. -->
{{STORAGE_TEXT}}

```mermaid
flowchart LR
    {{STORAGE_NODES_AND_EDGES}}
```

The same `{{CONTRACT_TEST_FILE}}` suite runs against **every** backend — that
contract is what keeps the backend switch safe (AGENTS.md §12).

## Deployment shape

- {{DEPLOYMENT_BULLETS}}
- External inputs: {{EXTERNAL_INPUTS}}.
````

### 4.3 TASKS.md

````markdown
# Tasks

Implementation checklist for `{{PROJECT_NAME}}`. **This file is the single
source of truth for implementation status**: AGENTS.md states the direction and
rules; README.md describes install/use; ARCHITECTURE.md holds diagrams. Every
step below carries a `[ ]` / `[x]` marker; do not restate progress in the other
documents.

**Working protocol**
- **Checkpoints (⏸):** after each group the agent **asks the maintainer to
  continue** before starting the next group (keeps work reviewable).
- TDD per AGENTS.md §12: failing test first, then minimal code, same PR.
- Every group ends with: gates green ({{GATES_SHORT}}), `CHANGELOG.md` entry
  per §14, and this file updated.
- Open decisions (AGENTS.md §16) are consulted **at the group that needs
  them**, at the preceding ⏸ checkpoint.

## Finish plan ({{VERSION_LABEL}})

Decisions locked {{LOCK_DATE}} (docs-only, done):
{{LOCKED_DECISIONS_SUMMARY}}

- [x] Step 0 (docs-only): ADRs + updates to AGENTS.md, README.md, TASKS.md,
      CHANGELOG.md. No behavior changed.

{{FINISH_PLAN_STEPS}}

## G1 — {{GROUP_1_NAME}}

⏸ checkpoint after this group (asks: {{GROUP_1_QUESTIONS}})

- [ ] {{G1_ITEM_1}}
- [ ] {{G1_ITEM_2}}
- [ ] gates green; CHANGELOG entry

## G2 — {{GROUP_2_NAME}}

Needs decision(s): {{GROUP_2_DECISIONS}}

- [ ] {{G2_ITEM_1}}
- [ ] gates green; CHANGELOG entry
- ⏸ checkpoint (asks: {{GROUP_2_QUESTIONS}})

<!-- Repeat G3…Gn from Q8. Each group: purpose line, decisions needed,
     checkbox items, gates+CHANGELOG item, ⏸ checkpoint. -->

## Decisions (mirrors AGENTS.md §16)

| # | Decision | Default | Needed by / status |
|---|---|---|---|
{{DECISIONS_TABLE}}
````

### 4.4 README.md

````markdown
# {{PROJECT_NAME}}

<!-- optional badges: docs / CI / coverage -->

**{{PROJECT_NAME}}** is {{ONE_LINE_PURPOSE}}. {{SECOND_SENTENCE}}
{{IN_REPO_UI_NOTE}}

## Why

{{WHY}}

## Features

- {{FEATURE_1}}
- {{FEATURE_2}}
- {{FEATURE_3}}

## Quickstart (five minutes)

{{PREREQS_NOTE}}

```bash
{{QUICKSTART_COMMANDS}}
```

{{QUICKSTART_PROSE}}

## Installation

### Prerequisites
- {{PREREQUISITES}}

### Build & setup
```bash
{{INSTALL_COMMANDS}}
```

### Configuration
| Variable | Default | Purpose |
|---|---|---|
{{CONFIG_ROWS}}

{{CLI_NOTE}}

## Usage / API

{{USAGE_OR_API_TABLE}}
{{USAGE_EXAMPLE}}

{{ADVANCED_USAGE_SECTIONS}}

## Data model

{{DATA_MODEL_SUMMARY}} Binding rules: [AGENTS.md §7](AGENTS.md#7-data-model-binding).

## Storage and backup

{{BACKUP_RUNBOOK}}

## Security

{{SECURITY_SUMMARY}} Binding checklist: [AGENTS.md §11](AGENTS.md#11-security-rules).

## Development

Binding rules: [AGENTS.md](AGENTS.md) · diagrams:
[ARCHITECTURE.md](ARCHITECTURE.md) · status: [TASKS.md](TASKS.md) ·
contribution process: [CONTRIBUTING.md](CONTRIBUTING.md).

```bash
{{DEV_COMMANDS}}
```

## Releases

Versions follow SemVer and match `{{VERSION_FILE}}`; each release has an
annotated `vX.Y.Z` tag and a dated section in [CHANGELOG.md](CHANGELOG.md).
Current release: **{{CURRENT_VERSION}}**.

## License

{{LICENSE}} — see [LICENSE](LICENSE) ({{LICENSE_ADR}}).
````

---

## 5. Consistency checklist (run before declaring done)

- [ ] Every `{{PLACEHOLDER}}` resolved; no bare `TODO` left.
- [ ] Echo-back summary was confirmed by the user before writing.
- [ ] Status appears **only** in `TASKS.md`; rules **only** in `AGENTS.md`.
- [ ] AGENTS §3 module map matches ARCHITECTURE dependency diagram.
- [ ] Decision register (AGENTS §16) and TASKS decisions table agree.
- [ ] All cross-links resolve; anchors match headings.
- [ ] Command tables contain real commands for the chosen stack.
- [ ] `N/A — reason` used for sections that do not apply (none silently dropped).
- [ ] TDD / gates / Definition of Done reflect the chosen quality policy.
- [ ] BCP-14 keywords stated once in AGENTS.md and used consistently.

## 6. Maintenance loop (hand this to the agent on later sessions)

- **New decision:** discuss → ADR in `docs/adr/` → AGENTS §16 → README if
  user-visible → implement test-first → tick the TASKS item.
- **New work:** add it to `TASKS.md` only; never add status notes to AGENTS or
  README.
- **Rule change:** edit AGENTS.md first, then adjust ARCHITECTURE/README links;
  AGENTS.md wins on conflict.
- **Session hygiene:** run `{{BASELINE_CMD}}` at start and end; report the diff
  so changes are reviewable even across long sessions.
