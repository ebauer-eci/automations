# Workflow Guide

A plain-language walkthrough of the ECI Builder automation commands—from a raw GitHub issue all the way to a tested **Draft PR**.

---

## 1. The Big Picture

Every feature or bug fix moves through the same predictable sequence:

```text
  GitHub Issue (#N) or Raw Idea
        │
        ▼
  1. /sync [<N>]       ──▶ Pulls assigned GitHub plans into Bolt Enterprise
        │                  for review and records the plan-review verdict
        ▼
  2. /spec <N | text>  ──▶ Feeds an issue or plain-text idea into /grill-with-docs
        │                  (grilling + domain-modeling) to settle spec-rules,
        │                  GLOSSARY.md, and docs/adr/, then hands off to /to-spec
        │                  (publishes Request + Spec + Decisions secret gists &
        │                  updates issue body with 1.) Design checklist, or outputs
        │                  spec + decisions in chat; use /spec-revision for edits)
        ▼
  3. /scope <N>        ──▶ Splits overscoped issues into child sub-issues
        │                  (or hands right-sized issues straight to /plan)
        ▼
  4. /plan <N>         ──▶ Publishes the plan as a secret GitHub Gist, links it
        │                  in a concise Implementation Plan comment and the
        │                  1.) Design checklist, and labels Ready or Incomplete
        ▼
  5. Review & Decisions ─▶ Resolve any [GAP-*] or ADR blockers (see PLAN-REVIEW-GUIDE.md),
        │                  then re-run /plan <N> (or /sync <N>) until Ready
        ▼
  6. /build <N>        ──▶ Implements on feature/, tests, reviews and opens Draft PR(s)
     /build rework <N...>  ─▶ /grill-with-docs → Revisions → Ready plan → updates open PR(s) (or new feature/ Draft PR)
        │
        ▼
  7. /review <N>       ──▶ Runs diff-scoped bugbot + security-review for #<N>
        │
        ▼
  8. /test <N> [--full] ─▶ Runs scoped unit/related tests (or full suites with --full/full)
```

*(Note: When you pass only an issue number like `6484`, all commands default to `sierradata/com.sierradata.frontend` unless you specify `owner/repo#<number>`.)*

---

## 2. When to Start Where

You do not always have to start at Step 1. Pick your entry point based on where the issue stands today:

| Starting Point | When to Use It | Example |
| :--- | :--- | :--- |
| **Start at `/sync`** | Plans were already generated and posted on GitHub (for example by `/scope` or daily automation), and you want to pull them into your **Bolt Enterprise** workspace/tracker for review. | `/sync` or `/sync 6585` |
| **Start at `/spec`** | You have a raw plain-text idea or an underspecified GitHub issue that needs requirements sharpened (`spec-rules`), shared domain terms captured (`GLOSSARY.md`), and any hard trade-offs recorded (`docs/adr/`) before `/scope` or `/plan`. | `/spec 6595` or `/spec Add offline barcode scanning` |
| **Start at `/scope`** | You have a broad, multi-part, or cross-repo GitHub issue that may hide prerequisites, unrelated features, or open blockers. | `/scope 6484` |
| **Start at `/plan`** | The issue is already focused and well-sized (or you want to plan the past 7 days of open issues), and it needs a published `Implementation Plan` gist/comment and readiness check. | `/plan 6585` or `/plan` |
| **Start at `/build`** | The issue already has an approved `Implementation Plan` labeled **`Ready`** (or use `/build rework <issues>` when addressing QA/review rework feedback). | `/build 6585` or `/build rework 6585` |
| **Run `/review`** | You want to run diff-scoped `bugbot` and `security-review` for an issue across touched repos. | `/review 6585` |

---

## 3. Step-by-Step Walkthrough

### Step 1: `/sync` or `/sync <issue>` — Pull Plans Into Your Workspace & Tracker
- **Input:**
  - `/sync` — finds all open GitHub issues assigned to you (`@me`) that already have an `Implementation Plan` comment and skips any already synced/tracked.
  - `/sync <issue>` — refreshes a specific issue's latest `Implementation Plan` comment without creating duplicate tracker tasks.
- **What it does:**
  1. Resolves your GitHub login and pulls the latest plan from each target issue's `# Implementation Plan` comment (fetching the linked secret GitHub Gist when present, or falling back to legacy inline comments).
  2. Saves or updates `docs/issue-<number>-plan.md` in **Bolt Enterprise** (and keeps the linked secret GitHub Gist and issue comment in parity if `docs/` is updated locally).
  3. Evaluates each plan against `plan-rules` and `plan-review` and records the verdict (`Ready`, `Not Ready`, `Incomplete`, or `Stale`) in the **For Review** task (`internal_notes` + `ready` / `incomplete` tag).
  4. Prints a concise summary of every synced plan, its verdict, and any open blockers.

### Step 2: `/spec <issue | text>` — Sharpen Specs & Build Domain Docs (`GLOSSARY.md` / `docs/adr/`)
- **Input:**
  - A GitHub issue reference (`/spec 6595`, `/spec #6595`, or `/spec sierradata/com.sierradata.backend#123` — fetches the issue `title`, `body`, and `comments` via GitHub MCP / `gh`; defaults to `sierradata/com.sierradata.frontend`).
  - Or plain text (`/spec Add offline barcode scanning`).
- **What it does:**
  1. Looks up codebase facts and existing `GLOSSARY.md` / `GLOSSARY-MAP.md` / `docs/adr/` files across touched repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`; ignoring `nodeskeleton`) before asking questions.
  2. Feeds the issue context or plain-text brief into **`/grill-with-docs`**, which runs **`grilling`** (round-by-round design-tree questions with `❓ Qn` and `➡️` recommendations, waiting for your answers between rounds—or stopping after Round 1's `❓ Qn` + `➡️` frontier without writing a spec or `[GAP-*]` placeholders when running as a background worker) alongside **`domain-modeling`**.
  3. Updates `GLOSSARY.md` inline as domain terms crystallize (lazily created, pure vocabulary, zero implementation details) and offers sparse ADRs in `docs/adr/` only when a decision is hard to reverse, surprising without context, and the result of a real trade-off.
  4. Once you answer all rounds and confirm you are ready for the spec to be generated, `/spec` invokes **`to-spec`** (`skills/to-spec/SKILL.md`): it confirms your testing **seam(s)** first, then synthesizes the `spec-rules`-aligned specification and companion **decisions** file (`issue-<number>-decisions.md` alongside `issue-<number>-spec.md`, recording every `/grill` question encountered and its settled answer)—for a GitHub issue, archiving the original request to a secret `issue-<number>-request.md` gist (preserving any existing `Request` link on re-run), publishing the full spec (`issue-<number>-spec.md`) and decisions file (`issue-<number>-decisions.md`) to **secret** GitHub Gists (`public: false`), and replacing the issue body with the `1.) Design` checklist (`Request` checked/linked and `[Specification](<spec-gist-url>) / [Decisions](<decisions-gist-url>)` checked/linked, keeping any existing `Implementation Plan` state) plus all spec sections except `Implementation Decisions` and `Testing Decisions` (without applying `Ready`/`ready-for-agent`); or outputting the full spec and decisions record in chat (or local `<slug>-spec.md` / `<slug>-decisions.md`) for plain-text `/spec`.
- *(Supporting commands: You can also invoke **`/grill-with-docs`** directly inside a repository when you want a `grilling` + `domain-modeling` session without GitHub issue intake, **`/to-spec`** when decisions are already settled in the current conversation and just need synthesis, or **`/spec-revision`** (`skills/spec-revision/SKILL.md`) to revise an existing spec and decisions file while deciding whether `/grill-with-docs` must re-run and syncing any published secret gists and `1.) Design` issue body.)*

### Step 3: `/scope <issue>` — Size and Split Overscoped Issues
- **Input:** An individual GitHub issue number or reference (`/scope 6484` or `/scope sierradata/com.sierradata.frontend#6484`).
- **What it does:**
  1. Reads the issue body, comments, `labels`, `assignees`, and existing sub-issues, and checks the real code across affected repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`; ignores `nodeskeleton`).
  2. **If already right-sized:** Does not split unnecessarily—explains why it fits in one slice and runs `/plan` directly on the issue.
  3. **If overscoped:** Decomposes it into a **shared foundation/prerequisite slice** (if needed), **independent vertical slices**, and **isolated blocked/deferred slices** so blockers do not hold back ready work.
  4. Confirms or creates the child issues in GitHub, copies the parent's `assignees` and area/product labels, links every child as a GitHub sub-issue, posts a summary comment on the parent issue, and runs `/plan` on each child (`Ready` or `Incomplete`).
- **What to check next:** Read the summary comment on the parent issue to see the dependency order, which child issues are already `Ready`, and which ones have isolated blockers.

### Step 4: `/plan <issue>` — Generate or Refresh the Implementation Plan
- **Input:** A single issue (`/plan 6585`) or no arguments (`/plan`) to batch-plan open issues from the past 7 days that lack an up-to-date plan.
- **What it produces:**
  - Audits the real codebases and applies `spec-rules`, `spec-review`, `plan-rules`, and `plan-review` in `Suggest` / `Draft` mode (never edits application code).
  - Publishes (or updates in place) the full plan—containing the codebase baseline, `[GAP-*]` / `Blocker #*` items, `[REQ-*]` requirements, `[TASK-*]` tasks with acceptance criteria and tests, and cross-repo merge order—as a **secret GitHub Gist** (`issue-<number>-plan.md`).
  - Posts or updates a concise comment on the GitHub issue starting with `# Implementation Plan: ...` that links the secret gist and summarizes the verdict, target repositories, and any open blockers (never pasting the full plan body inline).
  - Updates the issue description's `1.) Design` checklist (`- [x] [Implementation Plan](<plan-gist-url>)`), preserving existing `Request`/`Specification`/`Decisions` links and the rest of the issue description.
  - Syncs `docs/issue-<number>-plan.md` (in strict parity with the gist) and a **For Review** task in **Bolt Enterprise**.
  - Applies the **`Ready`** label on GitHub if all spec and plan checks pass, or **`Incomplete`** if open blockers or gaps remain.
- **When to re-run it:** Whenever you answer `[GAP-*]` or ADR questions on the GitHub issue—or whenever the issue requirements change (`Stale`)—re-run `/plan <issue>` so the plan is regenerated from scratch and flipped to **`Ready`**.

### Step 5: Review & Unlock `Ready`
- Open the synced plan (or follow the secret gist linked in the GitHub `Implementation Plan` comment) and review it using the checklist in the **[Plan Review Guide](./PLAN-REVIEW-GUIDE.md)**.
- If the plan is **`Incomplete`** or **`Ready with Proposed Defaults`**:
  1. Reply on the GitHub issue (or in Cursor chat) referencing each `[GAP-*]` or `Blocker #*` ID explicitly to answer, confirm, or override.
  2. Re-run **`/plan <issue>`** to regenerate the plan with your decisions and update the GitHub label to **`Ready`** (or run **`/sync <issue>`** if the updated plan is already on GitHub and just needs to be pulled and re-verified).

### Step 6: `/build <issue>` or `/build rework <issues>` — Implement Plans & Rework Fixes
- **Standard (`/build <issue>`):**
  - Requires the issue's `Implementation Plan` to have a **`Ready`** decision state (otherwise `/build` stops immediately and prints open `[GAP-*]` blockers).
  - Resolves target repositories and merge/wave order, creates `feature/<short-slug>` off `dev` (or a stacked parent PR branch), implements `[TASK-01..N]`, runs bounded, non-interactive, fail-fast file-scoped unit tests (`timeout 90s` unit / `timeout 180s` targeted integration, explicit `<test-files>` first, filtering non-code files and wide `index.js` barrels before `--findRelatedTests` / `vitest related`, `--passWithNoTests` on ad-hoc related runs only; `--watchAll=false --bail=1 --forceExit` on Jest via `yarn unit-test -- ...` on backend — never bare `npx jest --findRelatedTests` — or `yarn test`/`npx jest` on mobile; `--bail=1` on frontend Vitest) and changed-file lint once per repo, triages hangs with `timeout 30s npx jest --runInBand --detectOpenHandles <file>` (or `yarn unit-test -- ...`) to fix leaked timers/clients (2-attempt retry cap), passes **`business-rule-review`** (for backend/domain/SQL), and opens **Draft PR(s)** (pushing with a bounded timeout and 2-attempt retry cap since `com.sierradata.frontend`'s `.husky/pre-push` hook runs full `vitest run` on `git push`).
- **Rework (`/build rework <issues>`):**
  - Parses and deduplicates one or more issue numbers (`/build rework 6585` or `/build rework 6483 6484`), loads each issue, its `Implementation Plan`, and its rework feedback comment(s).
  - Summarizes **Requested Fixes** and **Why Each Was Missed**, including original scope exclusions. Re-runs `/grill-with-docs` per issue against the existing spec, decisions, docs, plan and feedback. Waits for user confirmation before appending findings and clarifications to `## Revisions` and recording answers in the companion decisions file.
  - Reviews and syncs the revised spec per `/spec-revision` (including published secret gists and issue body). Refreshes the `Stale` plan via `/plan <N>` and requires `Ready` before branching. Uses the revised spec for fixes, regression tests and diff review.
  - Checks out each existing open PR branch associated with the issue (never creating `rework/` branches or stacked rework PRs over open PRs; falling back to a new `feature/<short-slug>` branch off `dev` and a new Draft PR only if a prior PR is already merged or the rework touches a repo without an open PR for the issue), implements fixes + tests using the same bounded fail-fast checks, hang triage, and push timeout guards, passes **`business-rule-review`** strictly scoped to `origin/dev...HEAD` / `dev...HEAD`, pushes commits directly to the open PR branch(es), and updates the PR description/checklist (or opens the fallback Draft PR) with the rework summary and fix details.

### Step 7: `/review <issueNumber>` — Run `bugbot` & `security-review` for an Issue
- **Input:** An issue number or reference (`/review 6585`, `/review #6585`, or `review sierradata/com.sierradata.frontend#6585`).
- **What it does:**
  1. Resolves touched workspace repositories (`~/projects/com.sierradata/*`) and the issue's active `feature/` branch or linked PR.
  2. Runs **`bugbot`** and **`security-review`** strictly scoped to `origin/dev...HEAD` / `dev...HEAD` (never the whole repository) and reports findings per repo.
- *(Note: Because Cursor has a built-in `~/.cursor/skills-cursor/review/SKILL.md` that prompts for Bugbot vs. Security Review on bare `/review`, pass `<issueNumber>` to run both for the issue.)*

### Step 8: `/test <issue> [--full]` — Run Scoped Unit Tests (or Full Suites) Without Modifying Code
- **`/test <issue>`** (`/test 6582` or `/test #6582`): Resolves the repositories touched by the issue and prefers each repo's fast unit-test script with non-interactive, fail-fast, force-exit flags (`yarn test:unit --bail=1` on frontend, `yarn unit-test -- --watchAll=false --bail=1 --forceExit ...` on backend — never bare `npx jest --findRelatedTests` — and `yarn test --watchAll=false --bail=1 --forceExit` on mobile), passing explicit `<test-files>` first or filtering non-code files and wide `index.js` barrels out of `<changed-files>` before `npx vitest related --run --bail=1` / `--findRelatedTests` (`--passWithNoTests` on ad-hoc related runs only). Runs with bounded shell timeouts (`timeout 90s` unit / `timeout 180s` targeted `yarn integration-test -- --bail=1 --forceExit <specific-test-files>`), triages hangs via `timeout 30s npx jest --runInBand --detectOpenHandles <file>` (or `yarn unit-test -- ...`) with a 2-attempt retry cap, and skips repos with no qualifying unit script or no testable issue/related files instead of falling back to full suites. *(Note: `com.sierradata.frontend`'s `.husky/pre-push` hook runs full `vitest run` on `git push`, so push commands should also use a bounded timeout and 2-attempt retry cap.)*
- **`/test <issue> --full`** (or `/test <issue> full`): Resolves the same touched repositories and runs the full test suites (`yarn test`, `integration.tests.sh`, Playwright) in every qualifying repo.
- Both modes run read-only without modifying code and report pass/fail/skipped results per repo.

---

## 4. Which Command Should I Run Next?

| Current Issue State | What to Run Next | Why |
| :--- | :--- | :--- |
| GitHub issues assigned to you already have `Implementation Plan` comments not in your tracker | `/sync` | Imports new plans into **Bolt Enterprise** and reports their `plan-rules` / `plan-review` verdicts. |
| A specific GitHub issue's `Implementation Plan` gist or comment was updated externally | `/sync <issue>` | Refreshes `docs/issue-<number>-plan.md` and re-evaluates its verdict without duplicating tasks. |
| Raw idea or unclear GitHub issue needs requirements & terminology settled first | `/spec <issue \| text>` | Runs `/grill-with-docs` (`grilling` + `domain-modeling`) against `spec-rules`, updates `GLOSSARY.md` / `docs/adr/` inline, records `/grill` Q&A in a companion decisions file, and finishes with `/to-spec` (archiving Request, Spec, and Decisions to secret gists and updating the issue body with the `1.) Design` checklist, or outputting in chat). |
| Existing spec & decisions file need a correction or amendment | `/spec-revision <issue \| path> <correction>` | Triages whether `/grill-with-docs` must re-run (stopping with Round 1's `❓ Qn` + `➡️` frontier if running as a background worker), updates the spec and decisions files, re-verifies `spec-rules`/`spec-review`, and syncs published secret gists and `1.) Design` issue body. |
| You want a direct `grilling` + `domain-modeling` session in a repo without issue lookup | `/grill-with-docs` | Runs round-by-round design-tree grilling and updates `GLOSSARY.md` / `docs/adr/` directly. |
| Decisions are already settled in conversation and ready to synthesize into a spec | `/to-spec` | Confirms testing seam(s) and synthesizes the conversation into a spec and decisions file (archiving Request, Spec, and Decisions to secret gists and updating a supplied GitHub issue's `1.) Design` checklist + body, or outputting in chat) without re-interviewing. |
| Brand-new large or multi-repo issue, no plan yet | `/scope <issue>` | Checks if it needs splitting into prerequisite, parallel, and blocked sub-issues before planning. |
| Focused, single-slice issue with no `Implementation Plan` comment/gist | `/plan <issue>` | Audits the codebases, publishes the `Implementation Plan` as a secret GitHub Gist linked in an issue comment, and labels it `Ready` or `Incomplete`. |
| Several open issues from the last 7 days have no plan yet | `/plan` | Batch-plans recent open issues missing an up-to-date `Implementation Plan` gist/comment. |
| Plan is labeled **`Incomplete`** with open `[GAP-*]` or ADR questions | Post answers on GitHub → `/plan <issue>` | Records your decisions and re-audits the plan from scratch to unlock **`Ready`**. |
| Plan is **`Ready with Proposed Defaults`** | Confirm or override `[GAP-*]` defaults → `/plan <issue>` *(if overridden)* | Locks in defaults before coding; if all defaults are confirmed, proceed to `/build`. |
| Plan was modified after approval (**`Stale`**) or failed structural checks (**`Not Ready`**) | `/plan <issue>` | Regenerates and re-reviews the full plan against current requirements. |
| Plan is labeled **`Ready`** and prerequisites/earlier Waves have landed | `/build <issue>` | Implements tasks on `feature/` branches, passes tests and `business-rule-review`, and opens Draft PR(s). |
| Issue(s) have QA or review rework feedback comments | `/build rework <issues>` | Re-runs `/grill-with-docs`, appends `Revisions` to each existing spec, refreshes plans to `Ready`, then implements, tests and reviews fixes directly on the existing open PR branch(es) and updates the PR(s) (falling back to new `feature/` Draft PR(s) if no open PR exists or prior PRs are already merged). |
| You want to run `bugbot` and `security-review` for an issue | `/review <issueNumber>` | Runs diff-scoped `bugbot` and `security-review` (`origin/dev...HEAD` / `dev...HEAD`) across touched repos. |
| Issue has active `feature/` branches or linked PRs and you want fast issue-scoped unit tests | `/test <issue>` | Runs `test:unit` / `unit-test` / `test` on issue test files (or `vitest related` / `jest --findRelatedTests` on changed source files); skips repos with no testable files instead of running full suites. |
| Issue has active `feature/` branches or linked PRs and you want full-suite regression coverage | `/test <issue> --full` | Runs full test suites (`yarn test`, `integration.tests.sh`, Playwright) in every qualifying repo touched by the issue (`full` or `--full`). |
