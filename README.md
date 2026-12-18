# ECI Builder Automations

SDLC skills and design-governance rules for **ECI Builders**, packaged as a Cursor plugin (`builder-automations` in `ebauer-eci/automations`).

| Command | Example | Description |
| :--- | :--- | :--- |
| **`/sync`** | `/sync` or `/sync 6585` | Pull the latest `Implementation Plan` comments from open GitHub issues assigned to you (or refresh a specific issue), evaluate against `plan-rules` / `plan-review`, sync **For Review** tasks, and report verdicts. |
| **`/spec`** | `/spec 6595` or `/spec Add offline barcode scanning` | Feed a GitHub issue (`#N` or `owner/repo#N`) or plain-text idea into `/grill-with-docs` (`grilling` + `domain-modeling`) aligned with `spec-rules`, updating `GLOSSARY.md` and `docs/adr/` inline, recording every `/grill` question and settled answer in a companion decisions file, then handing off to `/to-spec` (archiving the request, full spec, and decisions record as secret GitHub Gists and updating the issue body with a `1.) Design` checklist, or outputting in chat for plain text). |
| **`/spec-revision`** | `/spec-revision 6595 <correction>` | Revise an existing spec and its decisions file; decide whether `/grill-with-docs` must re-run (stopping with Round 1's `❓ Qn` + `➡️` frontier if running as a background worker), re-verify `spec-rules` and `spec-review`, and sync any published secret gists and `1.) Design` issue body. |
| **`/scope`** | `/scope 6484` | Evaluate an individual GitHub issue; if overscoped, split into right-sized child sub-issues, isolate blockers, copy assignees/labels, link sub-issues, and generate child `Implementation Plan`s with `Ready`/`Incomplete` labels. |
| **`/plan`** | `/plan 6585` or `/plan` | Author and publish a rule-compliant `Implementation Plan` as a secret GitHub Gist linked in a concise GitHub issue comment and the issue's `1.) Design` checklist (updating any existing plan gist/comment), sync to **Bolt Enterprise**, and apply `Ready`/`Incomplete` labels. |
| **`/build`** | `/build 6585` or `/build rework 6483 6484` | Implement a `Ready` plan on `feature/` branches. Rework first re-runs `/grill-with-docs`, revises the spec and refreshes the plan, then pushes fixes directly to the issue's existing open PR branch(es) (falling back to new `feature/` Draft PR(s) if no open PR exists or prior PRs are already merged). Both run scoped tests/lint, pass `business-rule-review` when applicable, and open or update PR(s). |
| **`/review`** | `/review 6585` | Run `bugbot` and `security-review` strictly scoped to `origin/dev...HEAD` / `dev...HEAD` for an issue across touched workspace repos. |
| **`/test`** | `/test 6582` or `/test 6582 --full` | Run file-scoped unit tests (`test:unit` on frontend, `unit-test` on backend, `test` on mobile) or related tests (`vitest related` / `jest --findRelatedTests`) for an issue with no full-suite fallback, or pass `--full` / `full` for full suites (`yarn test`, `integration.tests.sh`, Playwright). |
| **`/grill-with-docs`** | `/grill-with-docs` | *(Supporting)* Run a round-by-round `grilling` + `domain-modeling` interview directly in a repo to settle design decisions and maintain `GLOSSARY.md` and `docs/adr/` inline. |
| **`/to-spec`** | `/to-spec` or `/to-spec sierradata/com.sierradata.frontend#6595` | *(Supporting)* Synthesize settled conversation context into a spec and companion decisions record (confirming test seams first, no fresh interview) and, when targeting a GitHub issue, archive the original request, full spec, and decisions file to secret GitHub Gists and update the issue body with the `1.) Design` checklist (`[Specification](...) / [Decisions](...)`) and non-implementation spec sections (or output in chat). |
| **`/spec-review`** | `/spec-review` | *(Supporting)* Audit a specification for Definition of Ready compliance, placeholders, NFR/security boundaries, and architecture/contract consistency. |
| **`/plan-review`** | `/plan-review` | *(Supporting)* Audit an implementation plan for bi-directional `[REQ-xx]` ↔ `[TASK-xx]` traceability, cross-repo sequencing, and deterministic acceptance criteria. |

> **Guides:** Read the [Workflow Guide](./WORKFLOW-GUIDE.md) for the step-by-step `/spec` → `/scope` → `/plan` → `/build` → `/review` → `/test` flow, the [Plan Review Guide](./PLAN-REVIEW-GUIDE.md) for a plain-language walkthrough of plan sections, `[REQ-*]` / `[TASK-*]` / `[GAP-*]` tags, `Ready` vs `Incomplete`, and how to resolve blockers, and the [SDLC Alignment Roadmap](./ROADMAP.md) for how `builder-automations` maps to ECI's SDLC Gates 1–3 and upcoming milestones.

---

## Core Workflow Skills

### 1. `/sync` — Pull Assigned GitHub Plans & Review Verdicts

**When to use:** Importing newly posted `Implementation Plan` comments from open GitHub issues assigned to you—or refreshing an existing plan file and review verdict for a specific issue.

**Examples:**
- `/sync` *(pulls all open issues assigned to `@me` with an `Implementation Plan` comment, skipping issues already synced/tracked)*
- `/sync 6585` *(targeted sync/refresh for a specific issue without creating duplicate tracker tasks)*
- `sync sierradata/com.sierradata.frontend#6585`

*(Defaults to `sierradata/com.sierradata.frontend` when only an issue number is provided.)*

**Behavior:**
1. **User & Issue Discovery:** Resolves the current GitHub user (`gh api user --jq .login` or GitHub MCP `get_me`) and fetches open assigned issues (in batch mode, skipping issues already tracked in `for-review`, `in-progress`, `queued`, `done`, or `canceled`).
2. **Plan Extraction & Storage:** Extracts the latest plan from each target issue's `Implementation Plan` comment (fetching the linked secret GitHub Gist when present, or falling back to legacy inline comments) and writes/updates `docs/issue-<number>-plan.md` in the **Bolt Enterprise** project store (keeping any updated local plan in parity with its GitHub Gist and issue comment).
3. **Governance Evaluation:** Audits each plan against `plan-rules` and `plan-review` (traceability, cross-repo seams/sequencing, acceptance criteria, test coverage) and determines its formal decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`).
4. **Tracker Sync & Report:** Creates a **For Review** task linking the `docs/` file (or updates the existing task's `internal_notes` and `ready`/`incomplete` tag on targeted refresh) and reports all synced plans and review verdicts.

**Outputs:**
- Saved/refreshed `docs/issue-<number>-plan.md` file(s)
- Synced **For Review** task(s) with verdicts in `internal_notes` and `ready`/`incomplete` tags
- Summary report of synced plans, review verdicts, and any open blockers

---

### 2. `/spec` — Interactive Spec & Domain Modeling

**When to use:** Sharpening an ambiguous GitHub issue or plain-text feature idea into a `spec-rules`-aligned specification—while capturing ubiquitous language and hard architectural decisions—before `/scope` or `/plan`.

**Examples:**
- `/spec 6595`
- `/spec sierradata/com.sierradata.backend#123`
- `/spec Add offline barcode scanning`

*(Defaults to `sierradata/com.sierradata.frontend` when only an issue number is provided.)*

**Behavior:**
1. **Input & Context Intake:** Accepts either a GitHub issue reference (fetching `title`, `body`, `comments`, `labels`, `assignees`, and linked PRs/sub-issues via GitHub MCP / `gh`) or a plain-text feature/problem brief.
2. **Fact Lookup First:** Audits affected workspace repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`; ignoring `nodeskeleton`) and existing `GLOSSARY.md` / `GLOSSARY-MAP.md` / `docs/adr/` files before asking questions.
3. **`/grill-with-docs` Interview (`grilling` + `domain-modeling`):** Feeds the context into `/grill-with-docs`, driving a round-by-round design-tree interview (`❓ Qn` + `➡️` recommended answers; stopping after Round 1's `❓ Qn` + `➡️` frontier without writing a spec or `[GAP-*]` placeholders if running as a background worker without direct user chat) while challenging terminology, testing edge-case scenarios, updating `GLOSSARY.md` inline, tracking every `/grill` question and settled answer, and offering `docs/adr/NNNN-slug.md` only when all three ADR gates hold.
4. **End-of-`/spec` `to-spec` Handoff:** Once you confirm shared understanding and readiness for spec generation, `/spec` runs `/to-spec` (`skills/to-spec/SKILL.md`), confirms the proposed testing seam(s) with you, and synthesizes both the `spec-rules`-aligned specification and the companion decisions file (`issue-<number>-decisions.md` alongside `issue-<number>-spec.md`, or `<slug>-decisions.md` alongside `<slug>-spec.md`)—when a GitHub issue was supplied, archiving the original issue description to a secret `issue-<number>-request.md` gist (preserving any existing `Request` link on re-run), publishing the full spec (`issue-<number>-spec.md`) and decisions file (`issue-<number>-decisions.md`) to **secret** GitHub Gists (`public: false`), and replacing the issue body with the `1.) Design` checklist (`Request` checked/linked and `[Specification](<spec-gist-url>) / [Decisions](<decisions-gist-url>)` checked/linked, preserving any existing `Implementation Plan` link) plus all spec sections except `Implementation Decisions` and `Testing Decisions` (without applying `Ready`/`ready-for-agent`); or outputting the full spec and decisions record in chat for plain-text `/spec`.

**Outputs:**
- Inline updates to `GLOSSARY.md` (lazily created on first resolved term; zero implementation details)
- Qualifying ADR file(s) under `docs/adr/` (lazily created only when all three ADR gates pass)
- Secret `issue-<number>-request.md`, `issue-<number>-spec.md`, and `issue-<number>-decisions.md` GitHub Gists + updated issue body with `1.) Design` checklist (when an issue was supplied), or full spec + decisions record in chat (or local `<slug>-spec.md` / `<slug>-decisions.md`) for plain-text `/spec`

*(To revise or correct a settled spec later, use **`/spec-revision`** (`skills/spec-revision/SKILL.md`), which triages whether `/grill-with-docs` needs to re-run, updates both the spec and decisions files, re-verifies `spec-rules` and `spec-review`, and syncs any published secret gists and `1.) Design` issue body.)*

---

### 3. `/scope` — Evaluate & Decompose Issues

**When to use:** Starting from an unassigned/unscoped GitHub issue—especially large cross-repo specs—before committing to implementation planning.

**Examples:**
- `/scope 6484`
- `scope 6484`
- `scope sierradata/com.sierradata.frontend#6484`

*(Defaults to `sierradata/com.sierradata.frontend` when only an issue number is provided.)*

**Behavior:**
1. **Intake & Codebase Audit:** Reads the issue title, body, comments, `labels`, `assignees`, and existing sub-issues, then audits affected repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`, ignoring `nodeskeleton`) to verify real schemas, routes, and shared-file seams.
2. **Sizing Assessment:**
   - **Already Right-Sized:** Avoids unnecessary splitting; states why the issue is cohesive and runs the `/plan` workflow directly on that issue while preserving `assignees` and area/product labels.
   - **Overscoped:** Breaks the parent scope into:
     - **Shared Foundation / Prerequisite Slice(s)** (schema, permissions, core APIs, client plumbing)
     - **Independent Vertical Slices** (parallelizable backend + client deliverables)
     - **Isolated Blockers / Deferred Scope** (missing features, open ADRs, or ambiguous specs so they do not hold back unblocked slices)
3. **Confirmation & Child Creation:** Presents the breakdown (titles, `[REQ-xx]` coverage, target repos, dependencies, blockers) for confirmation unless immediate creation was authorized, then creates each child issue referencing `Part of <owner>/<repo>#<parentNumber>`.
4. **Metadata, Sub-Issues & Parent Summary:** Copies the parent's `assignees` and area/product labels (excluding per-issue readiness labels) to every child, links each child as a formal GitHub sub-issue, and posts a summary comment on the parent issue with the dependency map and coordination seams.
5. **Child Planning & Readiness Labeling:** Runs `/plan` on each newly created child issue, publishes each plan as a secret GitHub Gist linked in a concise `# Implementation Plan: ...` comment, applies `Ready` or `Incomplete`, and syncs plans/verdicts to the **Bolt Enterprise** Cursor project when applicable.

**Outputs:**
- Linked GitHub child sub-issues with inherited `assignees` and area/product labels
- Summary comment on the parent issue
- Secret GitHub Gist, linked `Implementation Plan` summary comment, and `Ready` / `Incomplete` label on every child issue

---

### 4. `/plan` — Author & Publish Implementation Plans

**When to use:** Creating or refreshing a rule-compliant `Implementation Plan` for a single issue or catching up on open assignments from the past week.

**Examples:**
- `/plan 6585`
- `plan sierradata/com.sierradata.frontend#6585`
- `/plan` *(weekly batch: plans open issues created or updated in the past 7 days missing an up-to-date `Implementation Plan` comment)*

*(Defaults to `sierradata/com.sierradata.frontend` when only an issue number is provided.)*

**Behavior:**
1. **Scope Resolution:** Targets the specified issue or queries open issues from the last 7 days needing an up-to-date plan.
2. **Governance & Reality Audit:** Applies `spec-rules`, `spec-review`, `plan-rules`, and `plan-review`; verifies actual schemas, backend OpenAPI/routes, and client caches/APIs across affected repos without inventing unverified endpoints.
3. **Traceable Plan Structure (`Suggest`/`Draft` mode):**
   - Extracts `[REQ-xx]` requirements and maps them to `[TASK-xx]` tasks in a bi-directional traceability matrix (no self-reported percentage completeness).
   - Documents cross-repo producer/consumer seams and merge/deployment order (`schema/DB → service API → mocks/client UI`).
   - Attaches deterministic acceptance criteria and automated test coverage (or an explicit waiver note) to every task.
   - Records a formal `plan-rules` decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`).
4. **Publication & Project Sync:** Publishes (or updates in place) the full plan as a **secret GitHub Gist** (`issue-<number>-plan.md`, never `--public`), posts or updates a concise GitHub issue comment headed by `Implementation Plan` (e.g., `# Implementation Plan: <Issue Title>`) linking the gist and summarizing verdict/blockers instead of embedding the full plan inline, updates the issue description's `1.) Design` checklist (`- [x] [Implementation Plan](<plan-gist-url>)`, preserving existing `Request` / `Specification` / `Decisions` links and description), saves/updates `docs/issue-<number>-plan.md` in the **Bolt Enterprise** project store in strict parity with the gist, and creates/updates the **For Review** task with the verdict and gist URL in `internal_notes`.
5. **Readiness Labeling:**
   - Applies `Ready` on GitHub (removing `Incomplete`) + `ready` tag in **Bolt Enterprise** when both spec and plan checks pass as `Ready`.
   - Applies `Incomplete` on GitHub (removing `Ready`) + `incomplete` tag in **Bolt Enterprise** when open blockers or `FAIL` findings remain.

**Outputs:**
- Secret GitHub Gist containing the full plan Markdown (`issue-<number>-plan.md`)
- Concise GitHub issue comment beginning with `# Implementation Plan` linking the secret gist and verdict
- Updated `1.) Design` checklist on the GitHub issue linking `[Implementation Plan](<plan-gist-url>)`
- Synced `docs/issue-<number>-plan.md` + **For Review** task in **Bolt Enterprise**
- `Ready` or `Incomplete` GitHub label and matching project tag

---

### 5. `/build` — Implement Ready Plans & Rework Fixes

**When to use:** Implementing a verified `Ready` plan (`/build <issueNumber>`), or addressing post-build QA/reviewer rework feedback (`/build rework <issueNumber(s)>`).

**Examples:**
- `/build 6585`
- `build docs/issue-6585-plan.md`
- `/build rework 6585`
- `/build rework 6483 6484`
- `/build rework #6483, #6484`

*(Defaults to `sierradata/com.sierradata.frontend` when only issue numbers are provided.)*

**Behavior:**
1. **Pre-Flight Readiness or Rework Analysis:**
   - **Standard (`/build <N>`):** Locates the synced plan (`docs/issue-<N>-plan.md` or GitHub `Implementation Plan` comment) and verifies the recorded decision state is `Ready`. If `Incomplete`, `Not Ready`, or `Stale`, **stops immediately** and surfaces open `[GAP-*]` blockers.
   - **Rework (`/build rework <N...>`):** Deduplicates issues and summarizes **Requested Fixes** and **Why Each Was Missed**, including original scope exclusions. Re-runs `/grill-with-docs` per issue using the existing spec, decisions, docs, plan and QA/reviewer feedback. Waits for confirmation, then appends findings and settled clarifications under `## Revisions` and updates the companion decisions record.
   - Follows `/spec-revision` for full spec review and local/secret gist/issue parity. A changed spec makes the plan `Stale`: re-run `/plan <N>` and require `Ready` before branching. Use the revised spec for implementation, regression tests and diff review.
2. **Branch Setup:** Resolves target repositories and dependency order (e.g., `com.sierradata.backend` before `com.sierradata.frontend` / `com.sierradata.mobile`, ignoring `nodeskeleton`). In standard mode, creates `feature/<short-slug>` off the resolved base branch. In rework mode, checks out the existing open PR branch(es) associated with the issue so fixes are pushed directly to the open PR(s) instead of creating `rework/` branches or stacked rework PRs (falling back to a new `feature/<short-slug>` branch off `dev` / the resolved integration branch only when a repo's prior PR is already merged or no open PR exists yet for that repo)—never committing directly to `dev` or using `cursor/`.
3. **Ordered Implementation & Repo Rules:** Executes `[TASK-01..N]` or rework fixes in dependency order while enforcing repository rules:
   - **`com.sierradata.backend`:** Follows `.cursor/rules/` and `.cursor/skills/v2-endpoint/SKILL.md` (domain invariants/transitions in `domain2`/`domain`, thin `Pg*Repository` with `SystemStatusMapper` & `PgAuditedWriter`, no domain fallback heuristics in `Pg*Queries` SQL, `z.strictObject` DTOs + `*ResponseMapper`s, never citing `SQL-Generator` paths).
   - **`com.sierradata.frontend` / `com.sierradata.mobile`:** Follows repo `.cursor/rules/` and keeps authoritative business rules on the backend.
4. **File-Scoped Verification (Bounded, Fail-Fast & Hang-Guarded):** Adds/updates tests, runs file-scoped checks once per repo with non-interactive, fail-fast, force-exit flags and bounded shell timeouts (`timeout 90s` unit / `timeout 180s` targeted integration; explicit test files first, filtering non-code files and wide `index.js` barrels before `--findRelatedTests` / `vitest related`, and allowing `--passWithNoTests` only on ad-hoc related runs — never bare `yarn test` on frontend/backend or full-repo `eslint .`):
   - **`com.sierradata.backend`:** `yarn check-v2-strict`, `yarn lint-v2`, `timeout 90s yarn unit-test -- --watchAll=false --bail=1 --forceExit <test-files>` (or `--findRelatedTests <changed-src-files>`; **never** bare `npx jest --findRelatedTests`), and `timeout 180s yarn integration-test -- --bail=1 --forceExit <specific-test-files>` only when DB/route integration behavior changed.
   - **`com.sierradata.frontend`:** `npx eslint <changed-files>`, `timeout 90s yarn test:unit --bail=1 <test-files>` / `timeout 90s npx vitest related --run --bail=1 <changed-src-files>`.
   - **`com.sierradata.mobile`:** `npx eslint <changed-files>`, `timeout 90s yarn test --watchAll=false --bail=1 --forceExit <test-files>` / `timeout 90s npx jest --watchAll=false --bail=1 --forceExit --findRelatedTests <changed-src-files>`.
   If a test run hangs or times out, triages with `timeout 30s npx jest --runInBand --detectOpenHandles <file>` (or `yarn unit-test -- ...`), fixes leaked timers/clients, and caps retries at 2 attempts.
5. **Mandatory Pre-PR Review Gate:** When touching backend, domain, application, repository, or SQL code, runs **`business-rule-review`** strictly scoped to the branch diff (`origin/dev...HEAD` / `dev...HEAD`, or `<base>...HEAD`), resolving all findings and re-running only tests/checks covering files modified by review fixes.
6. **Commit, Push & PR Publication / Update:** Commits and pushes the branch (using a bounded timeout and 2-attempt retry cap on `git push`—noting `com.sierradata.frontend`'s `.husky/pre-push` hook runs full `vitest run` on push). In standard mode (and rework fallback when no open PR exists or a prior PR is already merged), opens **Draft PR(s)** (`draft: true`) targeting the resolved base branch (`stack_on` when stacked in standard mode). In rework mode when an open PR exists, pushes directly to that PR's branch and updates its description/checklist as needed instead of opening a stacked rework PR. Links the issue(s) (`Part of ...` or `Fixes ...`), includes the rework summary in rework mode, and outputs a handoff report with PR URLs, commit SHAs, test/lint results, `business-rule-review` outcome, and any manual follow-ups.

**Outputs:**
- `feature/<short-slug>` branch(es) (or updated existing open PR branch(es) in rework mode) pushed to `origin`
- Newly opened Draft PR(s) or updated existing PR(s) linked to the tracking issue(s)
- Execution handoff report (PR URLs, SHAs, rework summary if applicable, test/lint results, `business-rule-review` outcome, manual follow-ups)

---

### 6. `/review` — Run `bugbot` & `security-review` for an Issue

**When to use:** Running `bugbot` and `security-review` on an issue's branch/PR diff (`origin/dev...HEAD` / `dev...HEAD`) across touched workspace repositories.

**Examples:**
- `/review 6585`
- `/review #6585`
- `review sierradata/com.sierradata.frontend#6585`

> **Built-in `/review` Note:** Cursor ships a built-in `~/.cursor/skills-cursor/review/SKILL.md` (`disable-model-invocation: true`) that prompts for Bugbot vs. Security Review on bare `/review`. Pass `<issueNumber>` (or invoke in natural language like `review 6585`) to run both `bugbot` and `security-review` for the issue.

**Behavior:**
1. **Issue & Branch/PR Resolution:** Resolves touched repositories under `~/projects/com.sierradata/*` (ignoring `nodeskeleton`) and locates the issue's active `feature/` branch or linked PR.
2. **Diff-Scoped Reviews:** Runs **`bugbot`** and **`security-review`** strictly against `origin/dev...HEAD` / `dev...HEAD` (never the whole repository) in each touched repo.
3. **Findings Report:** Summarizes `bugbot` and `security-review` findings per repository with file/line references and recommended next steps.

**Outputs:**
- Per-repository `bugbot` and `security-review` findings summary for the issue diff

---

### 7. `/test` — Run Scoped Unit Tests (or Full Suites) Across Issue Repositories

**When to use:** Running issue-scoped or related unit tests for a specific issue, or running full test suites across touched repos with `full`.

**Examples:**
- `/test 6582` *(issue-scoped / related unit tests only; no full-suite fallback)*
- `/test #6582`
- `/test 6582 --full` *(or `/test 6582 full` — full test suites across qualifying touched repos)*
- `test sierradata/com.sierradata.frontend#6582`

*(Defaults to `sierradata/com.sierradata.frontend` when only an issue number is provided.)*

**Behavior:**
1. **Resolve Touched Repositories:** Identifies every repository associated with the issue from its GitHub body/`Implementation Plan` (or `docs/issue-<N>-plan.md`), linked PRs/branches, or workspace repos with matching `feature/*<N>*` branches (ignoring `nodeskeleton`).
2. **Select Runner by Mode:**
   - **Default (no `full` flag):** Prefers each repo's fast unit-test script with non-interactive, fail-fast, and force-exit flags (`yarn test:unit --bail=1` on frontend, `yarn unit-test -- --watchAll=false --bail=1 --forceExit ...` on backend — never bare `npx jest --findRelatedTests` — and `yarn test --watchAll=false --bail=1 --forceExit` on mobile), avoiding `yarn test` when it chains E2E or `integration.tests.sh`. *(Note: `com.sierradata.frontend`'s `.husky/pre-push` hook runs full `vitest run` on `git push`, so push commands must use a bounded timeout and 2-attempt retry cap.)*
   - **With `--full` / `full`:** Runs full suites (`yarn test`, `integration.tests.sh`, Playwright) across qualifying touched repos.
3. **Select Scope (Default vs. `full`):**
   - **Default:** Passes explicit issue-created/modified `<test-files>` first, or filters `<changed-files>` (skipping non-code files and wide `index.js` barrels; `--passWithNoTests` allowed on ad-hoc related runs only) before running `npx vitest related --run --bail=1 <changed-src-files>` / `yarn unit-test -- --watchAll=false --bail=1 --forceExit --findRelatedTests <changed-src-files>` / `npx jest --watchAll=false --bail=1 --forceExit --findRelatedTests <changed-src-files>`. Skips the repo rather than falling back to the full suite if no issue or related tests apply.
   - **With `--full` / `full`:** Runs the full suite with no file filter.
4. **Run With Bounded Timeouts & Hang Triage (Read-Only):** Bounds unit runs at `timeout 90s` and targeted integration runs (`yarn integration-test -- --bail=1 --forceExit <specific-test-files>`) at `timeout 180s` without modifying code; on hangs/timeouts, runs `timeout 30s npx jest --runInBand --detectOpenHandles <file>` (or `yarn unit-test -- ...`) to surface leaked timers/clients, enforces a 2-attempt retry cap, and reports pass/fail/skipped results per repo.

**Outputs:**
- Per-repository test pass/fail summary (with branch, exact command run, and any failure details)
- List of touched repositories skipped (no qualifying test script or, in default mode, no issue-specific or related test files)

---

## Supporting Rules, Domain Modeling & Review Skills

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **`grill-with-docs`** | `skills/grill-with-docs/SKILL.md` | User-invoked orchestration skill that loads `grilling` and `domain-modeling` together for Cursor and `Skill`-tool harnesses (imported from [`mattpocock/skills`](https://github.com/mattpocock/skills)). |
| **`grilling`** | `skills/grilling/SKILL.md` | Model-invoked round-by-round design-tree interview primitive (`❓ Qn` + `➡️` recommended answers, looking up facts before asking decisions; imported from [`mattpocock/skills`](https://github.com/mattpocock/skills)). |
| **`domain-modeling`** | `skills/domain-modeling/SKILL.md` | Model-invoked discipline for challenging terminology, stress-testing edge cases, updating `GLOSSARY.md` inline (`GLOSSARY-FORMAT.md`), and writing sparse ADRs in `docs/adr/` (`ADR-FORMAT.md`) (imported from [`mattpocock/skills`](https://github.com/mattpocock/skills)). |
| **`to-spec`** | `skills/to-spec/SKILL.md` | User-invoked synthesis skill invoked at the end of `/spec` (or standalone) to confirm test seams and archive the request, full spec, and decisions record as secret GitHub Gists (updating a supplied GitHub issue body with the `1.) Design` checklist linking `[Specification](...) / [Decisions](...)` and non-implementation sections) or output them in chat without re-interviewing (imported from [`mattpocock/skills`](https://github.com/mattpocock/skills)). |
| **`spec-revision`** | `skills/spec-revision/SKILL.md` | Revises an existing spec and its decisions file, decides whether `/grill-with-docs` must re-run (enforcing the background-worker `❓ Qn` + `➡️` frontier stop guardrail), re-verifies `spec-rules` and `spec-review`, and syncs any published `to-spec` secret gists and `1.) Design` issue body. |
| **`spec-rules`** | `rules/spec-rules.mdc` | Enforces Definition of Ready, zero unresolved placeholders (`TODO`/`TBD`/`WIP`), handover prerequisites (scope, ADRs, contracts, NFRs, constraints, risks), and post-approval spec immutability (`Stale` on edit). |
| **`spec-review`** | `skills/spec-review/SKILL.md` | Audits specs for placeholders/ambiguous adjectives, NFR & security boundaries (auth, rate limiting, PII, timeouts), and architecture/contract consistency with existing schemas and ADRs. |
| **`plan-rules`** | `rules/plan-rules.mdc` | Enforces zero-trust coverage (no self-reported `%` scores), mandatory task-to-acceptance-criteria linkage, multi-repo producer/consumer & merge sequencing, full re-review on rejection, `Suggest`/`Draft` planner autonomy, and formal decision states (`Ready`, `Not Ready`, `Incomplete`, `Stale`). |
| **`plan-review`** | `skills/plan-review/SKILL.md` | Mechanically audits plans via forward/backward `[REQ-xx]` ↔ `[TASK-xx]` traceability matrices, cross-repo seam & sequencing checks, and deterministic pass/fail assertions + automated test coverage per task. |

> **Attribution:** `grill-with-docs`, `grilling`, `domain-modeling`, and `to-spec` are imported from [`mattpocock/skills`](https://github.com/mattpocock/skills) under the MIT License (`Copyright (c) 2026 Matt Pocock`; see the `LICENSE` file in each imported skill directory).

---

## Repository Structure

```text
.
├── .cursor-plugin/
│   ├── marketplace.json      # GitHub marketplace index for Cursor import
│   └── plugin.json           # builder-automations plugin manifest
├── .cursor/                  # Workspace-level discovery (for .code-workspace use)
│   ├── rules/
│   └── skills/
├── engineering/              # Human-readable SDLC reference docs by phase
│   ├── 1-design/
│   └── 2-build/
├── rules/                    # Plugin-root governance rules (.mdc)
└── skills/                   # Plugin-root Cursor skills (SKILL.md)
```
