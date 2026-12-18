---
name: build
description: Build a Ready implementation plan (/build <issueNumber>) on feature/ branches or re-run /grill-with-docs and revise the existing spec before fixing feedback (/build rework <issueNumber(s)>) by updating existing open PR branch(es) (or opening new feature/ Draft PR(s) when none exist or prior PRs are already merged), enforcing repo architecture rules, running file-scoped tests and lint, passing the mandatory pre-PR business-rule-review gate (when touching backend/domain/SQL), and opening or updating Draft PR(s).
model: gemini-4-hydrogen-medium
---

# Build
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable); pass `model: "gemini-4-hydrogen-medium"` when launching implementation, verification, or review subagents.

## 1. Trigger & Mode Resolution
**Objective:** Determine whether this is a standard plan build (`/build <issueNumber>`) or a rework build (`/build rework <issueNumber(s)>`), verify context, and isolate work on clean branches before writing code.

### Execution Procedure:
1. **Trigger & Mode Selection:**
   - **Standard Build Mode:** `/build <issueNumber>`, `build <issueNumber>`, or `build <plan>` (implements a `Ready` plan on `feature/`).
   - **Rework Mode:** `/build rework <issueNumber(s)>`, `/build rework #<issueNumber>`, `/build rework 6483 6484`, `/build rework #6483, #6484`, or `build rework <owner>/<repo>#<issueNumber>` (addresses post-build/QA rework feedback by updating existing open PR branch(es) associated with the issue, or falling back to new `feature/` Draft PR(s) when a repo has no open PR or its prior PR is already merged).
   - Default repository when only issue numbers are provided: `sierradata/com.sierradata.frontend`.
2. **Pre-Flight in Standard Build Mode (`/build <issueNumber>`):**
   - Locate the synced plan in the **Bolt Enterprise** project store (`docs/issue-<N>-plan.md`) or the corresponding GitHub `Implementation Plan` comment (fetching the linked secret GitHub Gist via `gh gist view <gistId-or-url> --raw` when the comment links a gist, and keeping `docs/`, gist, and comment in parity if updated).
   - Verify the recorded `plan-rules` / `plan-review` decision state is `Ready`.
   - If the state is `Incomplete` (or `Not Ready` / `Stale`), **stop immediately** before editing any code and surface the open `[GAP-*]` blockers (or missing contracts/approvals) for resolution.
3. **Pre-Flight in Rework Mode (`/build rework <issueNumber(s)>`):**
   - Parse and deduplicate all specified issue numbers in order.
   - For each issue, fetch the GitHub issue (title, body, labels, linked PRs/branches, and all comments), load its `Implementation Plan` (fetching any linked secret GitHub Gist via `gh gist view`) and/or synced `docs/issue-<N>-plan.md`, and read the rework feedback comment(s) (QA findings, tester notes, or reviewer checklists). If no rework feedback is present on an issue, **stop and surface that clearly** for that issue before editing code.
   - Before implementing, write a clear, per-issue plain-English summary covering:
     - **Requested Fixes:** An itemized list of every fix requested in that issue's rework feedback.
     - **Why Each Was Missed:** Explain each miss (for example: *missed requirement*, *edge case*, *wrong assumption*, or explicitly ***out of scope*** relative to the original `Implementation Plan`).
   - **Load the existing design.** Read the full `Specification` and companion `Decisions` from the issue's `1.) Design` secret gists or local `docs/issue-<N>-spec.md` and `docs/issue-<N>-decisions.md`. Read the linked `Request`, relevant glossary, ADRs and contracts. The issue body alone omits design details. Stop for missing or conflicting source material rather than reconstructing it.
   - **Re-run `/grill-with-docs` for each new feedback round**, even for local fixes. Follow `../spec-revision/SKILL.md` Path A (never Path B) and `../grill-with-docs/SKILL.md` (`grilling` + `domain-modeling`). Compare the design, plan and feedback with verified code. Reopen only affected decisions, update glossary/ADRs per the skill, ask the current `❓ Qn` questions with `➡️` recommendations and wait for answers each round. Without direct chat, return Round 1 to the coordinator and stop. Require explicit user confirmation of the settled scope and any changed test seams (`to-spec` Step 2) before writing the revision or implementing fixes.
   - **Append to `## Revisions` in the existing spec** (create the heading once). Add a chronological entry linking the feedback comments to findings, confirmed clarifications and rationale, affected `[REQ-*]`, expected behavior and regression criteria. Preserve prior entries. Follow `spec-revision` §3 to reconcile affected sections, record every new question and answer in the companion decisions file without erasing superseded answers, and run `spec-rules` and `spec-review` on the full revised spec.
   - **Sync before coding.** Follow `spec-revision` §4 and `to-spec` delivery rules. Keep local copies in parity. For published specs update the secret `Specification` and `Decisions` gists in place (secret replacements only if needed), preserve `Request` and the `Implementation Plan` checklist line, and refresh `1.) Design` links and issue prose including `Revisions`. Keep implementation/testing details in `Implementation Decisions` and `Testing Decisions`, excluded from the issue body. Do not publish local-only specs.
   - **Revalidate before branching.** A spec change makes the downstream plan `Stale`. Stop for failed spec review, sync errors or unresolved blockers. If the plan is stale, run `/plan <N>` against the revision. Require a fresh `Ready` review before coding. On resume, reuse an already confirmed revision for unchanged feedback and decisions; verify parity and readiness without appending again. Every issue sharing a branch/PR must pass.
4. **Resolve Repos, Base Branches & Branch Setup:**
   - Identify every target repository and the execution/merge order (for example, `com.sierradata.backend` before `com.sierradata.frontend` / `com.sierradata.mobile`, ignoring `nodeskeleton`).
   - Determine the base branch for each repo (`dev`, repo default/integration branch, or a stacked parent PR's `feature/...` branch when building on an unmerged upstream PR in Standard Build Mode).
   - **Standard Build Mode:** Create and check out `feature/<short-slug>` (for example, `feature/issue-<N>-<short-slug>`) off the resolved base branch.
   - **Rework Mode (Modify Existing Open PRs First; Never Stack `rework/` PRs):**
     - For each target repository, inspect open PRs associated with the issue(s) (via linked PRs on the issue, PRs referencing `#<N>`, or open PRs in the repo).
     - **Existing open PR found:** Fetch and check out that existing open PR's `head.ref` branch (pulling latest remote commits first) and apply rework commits directly to it — do **not** create a `rework/...` branch or open a stacked rework PR on top of an open PR.
     - **Edge cases — merged PR or repo with no open PR for the issue:** If the issue's prior PR in a repo is already merged, or if the rework touches a repository that does not yet have an open PR for the issue, fall back to creating and checking out a new `feature/<short-slug>` branch (for example, `feature/issue-<N>-<short-slug>`, or `feature/issues-<N1>-<N2>-<short-slug>` when multiple overlapping issues share a new branch) off `dev` / the resolved integration branch and opening a new Draft PR for that repo.
   - **Never** commit directly to `dev` and **never** use a `cursor/` branch prefix.

## 2. Implementation & Local Verification
**Objective:** Implement all planned tasks or rework fixes cleanly within repository architecture boundaries and prove local correctness before review gates run.

### Execution Procedure:
1. **Execute in Dependency Order:**
   - **Standard Build Mode:** Implement `[TASK-01..N]` sequentially or in strict dependency order, verifying each task's acceptance criteria and producer/consumer contracts against the real codebases.
   - **Rework Mode:** Use the revised spec (including `Revisions`), decisions and refreshed plan to implement all confirmed fixes, including those outside the original scope. Update backend/shared contracts before client UI and preserve unaffected `[REQ-*]` / `[TASK-*]` behavior.
   - **No Per-Task Full Suites:** Do **not** re-run full test suites or full-repo lint after each individual task in this step; run file-scoped checks once per repository in Step 3 below (leaving full regression and E2E suites to CI unless explicitly requested).
2. **Enforce Repository Rules:**
   - In **`com.sierradata.backend`**: follow `.cursor/rules/` and `.cursor/skills/v2-endpoint/SKILL.md` — keep all domain allowlists, invariants, validation rules, default status initialization, and state transitions in `domain2`/`domain` (never in `application2`/`application` use cases); keep `Pg*Repository` classes thin (scoped SQL + 1:1 reconstitution, `SystemStatusMapper`, `PgAuditedWriter`); never encode domain fallback heuristics in `Pg*Queries` SQL projections; use `z.strictObject` DTOs and co-located `*ResponseMapper`s; never cite `SQL-Generator` paths in code, comments, tests, or docs.
   - In **`com.sierradata.frontend` / `com.sierradata.mobile`**: adhere to each repo's `.cursor/rules/`, keep authoritative business rules on the backend, and match verified API contracts.
3. **Add/Update Tests & Run File-Scoped Checks:**
   - Add or update automated tests covering new behavior, rework fixes, and edge cases. For rework, cover each revision's regression criteria at the seams specified in the revised `Testing Decisions`.
   - Run **file-scoped** unit tests and changed-file linting once per touched repository before moving to review gates (never run bare `yarn test` on frontend/backend, full E2E suites, or full-repo `eslint .` during `/build` unless explicitly requested).
   - **Changed-File Filtering & Scoped Selection:** Pass **explicit test files first** when tests were created or modified. Before passing source files to `--findRelatedTests` / `vitest related`, filter `<changed-files>` to exclude non-code files (docs, JSON/YAML config, lockfiles, assets) and wide `index.js` barrel re-exports; allow `--passWithNoTests` only on ad-hoc related-test runs (never when explicit test files are expected to run).
   - **Non-Interactive, Fail-Fast & Force-Exit Commands (Bounded Timeouts — `timeout 90s` unit / `timeout 180s` targeted integration):**
     - **`com.sierradata.backend`:** `yarn check-v2-strict`, `yarn lint-v2` (or `npx eslint <changed-files>`), and file-scoped `timeout 90s yarn unit-test -- --watchAll=false --bail=1 --forceExit <test-files>` or `timeout 90s yarn unit-test -- --watchAll=false --bail=1 --forceExit --findRelatedTests <changed-src-files>` (**never** bare `npx jest --findRelatedTests`). Run `timeout 180s yarn integration-test -- --bail=1 --forceExit <specific-test-files>` only when DB/route integration behavior changed — never bare `yarn test` / `integration.tests.sh`.
     - **`com.sierradata.frontend`:** `npx eslint <changed-files>` (instead of full-repo `eslint .`) and `timeout 90s yarn test:unit --bail=1 <test-files>` or `timeout 90s npx vitest related --run --bail=1 <changed-src-files>` (never bare `yarn test`, which triggers full `vitest run` + Playwright E2E).
     - **`com.sierradata.mobile`:** `npx eslint <changed-files>` (instead of full-repo `eslint .`) and `timeout 90s yarn test --watchAll=false --bail=1 --forceExit <test-files>` or `timeout 90s npx jest --watchAll=false --bail=1 --forceExit --findRelatedTests <changed-src-files>`.
   - **Hang Triage & Retry Cap:** If any test command times out or hangs, isolate the offending file with `timeout 30s yarn unit-test -- --runInBand --detectOpenHandles <file>` (on `com.sierradata.backend`) or `timeout 30s npx jest --runInBand --detectOpenHandles <file>` (on Jest repos), fix any leaked timers, intervals, or unclosed DB/HTTP clients, and enforce a **2-attempt retry cap** before escalating rather than looping indefinitely.
   - Fix every test, typecheck, and lint failure before proceeding.

## 3. Standard Pre-PR Review Gate (Mandatory)
**Objective:** Pass the clean-architecture review gate against the branch diff before opening or updating a PR.

### Execution Procedure:
For rework, check the diff and tests against each issue's `Revisions` and updated acceptance criteria. Pass the revised spec and decisions to applicable reviewers as context, keeping review scoped to the diff.

1. **`business-rule-review` Review:** Whenever touching backend, domain, application, repository, or SQL code (for example, `com.sierradata.backend`, or client code introducing domain logic), run **`business-rule-review`** (launching the subagent with `model: "gemini-4-hydrogen-medium"` when available) strictly scoped to the branch diff (`origin/dev...HEAD` / `dev...HEAD`, or `<base>...HEAD` if branched from another integration branch — never the whole repository) and resolve all findings until **0 misplaced business rules** remain.
2. **Re-Verify After Fixes:** Re-run **only** the tests covering files modified by review-gate fixes, alongside `npx eslint <fixed-files>` (or `yarn lint-v2`) and `yarn check-v2-strict` when backend files changed, so the final commit is green without re-running unrelated suites.

## 4. PR Publication / Update & Handoff
**Objective:** Publish or update clean, traceable PR(s) and deliver a complete execution summary.

### Execution Procedure:
1. **Commit & Push:** Commit all verified changes on the target branch (the `feature/...` branch in Standard Build Mode or fallback Rework Mode, or the existing open PR's head branch in Rework Mode) with clear commit messages and push to `origin` (`timeout 180s git push -u origin <branch>`).
   - **`com.sierradata.frontend` Pre-Push Hook:** `com.sierradata.frontend` runs `.husky/pre-push` (full `vitest run`) automatically on `git push`. Always run `git push` with a bounded shell timeout (e.g., `timeout 180s git push -u origin <branch>`) and enforce a **2-attempt retry cap** if the pre-push hook hangs or fails before escalating.
2. **Open or Update PR(s):**
   - **Standard Build Mode & Rework Fallback (no open PR / prior PR already merged):** Create each new PR as a **Draft PR** (`draft: true`) by default targeting `dev` (or the resolved base/parent PR branch, setting `stack_on` when stacked in Standard Build Mode).
   - **Rework Mode (existing open PR):** Push rework commits directly to the existing open PR's branch (do **not** open a new stacked PR) and update the existing PR's description/checklist as needed to append/refresh the rework summary while preserving human edits and existing issue links.
   - Link every covered source issue in the PR description per repository conventions (for example, `Part of sierradata/com.sierradata.frontend#<N>` or `Fixes sierradata/<repo>#<N>`).
   - In **Rework Mode**, include the per-issue **Requested Fixes**, **Why Each Was Missed** (including any out-of-scope callouts), and **Fix Details** in the updated or newly created PR description.
3. **Final Handoff Report:** Report the following clearly in the final summary:
   - Updated or newly created Draft PR URL(s), target repo(s), branch name(s), and final commit SHA(s).
   - In **Rework Mode**, the per-issue rework summary (requested fixes, why each was missed / out-of-scope notes, and fix details).
   - Test, typecheck, and lint summary (exact commands run and pass/fail results).
   - Review-gate summary covering **`business-rule-review`** outcome (when applicable).
   - Any manual follow-ups required outside the sandbox (for example, `cd ios && pod install` on Mac, native mobile builds, or environment/secret steps).
