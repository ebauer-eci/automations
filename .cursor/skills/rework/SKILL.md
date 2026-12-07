---
name: rework
description: Address rework feedback on a GitHub issue by loading the issue, Implementation Plan, and rework comments, summarizing requested fixes and why each was missed (including out-of-scope items), implementing fixes on a rework/<issueNumber> branch off dev, passing pre-PR checks (tests, lint, bugbot, security-review, business-rule-review), and opening a Draft PR. Use when asked to rework an issue (e.g., "/rework <issueNumber>" or "/rework #<issueNumber>").
---

# Rework
---

## 1. Trigger & Pre-Flight
**Objective:** Load full issue and plan context, analyze rework feedback and root causes, and isolate fixes on a clean `rework/<issueNumber>` branch before writing code.

### Execution Procedure:
1. **Trigger Scope:** Activate when asked to rework an issue or address post-build/QA feedback (for example, `/rework <issueNumber>`, `/rework #<issueNumber>`, `rework <issueNumber>`, or `rework <owner>/<repo>#<issueNumber>`; defaulting to `sierradata/com.sierradata.frontend` when only an issue number is provided).
2. **Load Full Issue, Plan & Rework Feedback Context:**
   - Fetch the GitHub issue (title, body, labels, linked PRs/branches, and all comments).
   - Load the issue's `Implementation Plan` comment and/or synced plan in the **Bolt Enterprise** project store (`docs/issue-<N>-plan.md`) for full requirements, `[REQ-*]` / `[TASK-*]` scope, and architecture context.
   - Read the rework feedback comment(s) describing the fixes needed (for example, QA findings, tester notes, or reviewer checklists). If no rework feedback is present on the issue, **stop and surface that clearly** before editing code.
3. **Summarize Requested Fixes & Root Causes:**
   - Before implementing, write an easy-to-understand summary covering:
     - **Requested Fixes:** An itemized list of every fix requested in the rework feedback.
     - **Why Each Was Missed:** A plain-language explanation for each item (for example: *missed requirement*, *edge case*, *wrong assumption*, or explicitly ***out of scope*** relative to the original `Implementation Plan` — calling out out-of-scope items clearly while still implementing them).
4. **Resolve Repos, Base Branches & Branch Creation:**
   - Identify every target repository and dependency order (for example, `com.sierradata.backend` before `com.sierradata.frontend` / `com.sierradata.mobile`, ignoring `nodeskeleton`).
   - Determine the integration/base branch for each repo (`dev`, or the repo's default integration branch).
   - Create and check out a branch starting with `rework/<issueNumber>` (for example, `rework/<issueNumber>-<short-slug>`) off `dev` / the resolved integration branch. **Never** commit directly to `dev` and **never** use a `cursor/` branch prefix.

## 2. Implementation & Local Verification
**Objective:** Implement all requested rework fixes (including clearly noted out-of-scope items) cleanly within repository architecture boundaries and prove local correctness before review gates run.

### Execution Procedure:
1. **Implement Fixes in Dependency Order:** Address every requested fix in backend/shared contracts before client UI, verifying each fix against the real codebase and original `[REQ-*]` / `[TASK-*]` behavior so no existing functionality regresses.
2. **Enforce Repository Rules:**
   - In **`com.sierradata.backend`**: follow `.cursor/rules/` and `.cursor/skills/v2-endpoint/SKILL.md` — keep all domain allowlists, invariants, validation rules, default status initialization, and state transitions in `domain2`/`domain` (never in `application2`/`application` use cases); keep `Pg*Repository` classes thin (scoped SQL + 1:1 reconstitution, `SystemStatusMapper`, `PgAuditedWriter`); never encode domain fallback heuristics in `Pg*Queries` SQL projections; use `z.strictObject` DTOs and co-located `*ResponseMapper`s; never cite `SQL-Generator` paths in code, comments, tests, or docs.
   - In **`com.sierradata.frontend` / `com.sierradata.mobile`**: adhere to each repo's `.cursor/rules/`, keep authoritative business rules on the backend, and match verified API contracts.
3. **Add/Update Tests & Run Targeted Checks:**
   - Add or update automated tests covering each rework fix and edge case.
   - Run repo-appropriate checks for all touched files before moving to review gates (for example, in backend: `yarn check-v2-strict`, `yarn lint-v2`, and targeted `yarn unit-test` / integration tests; in frontend/mobile: `yarn lint` and `yarn test:unit` / `yarn test`).
   - Fix every test, typecheck, and lint failure before proceeding.

## 3. Standard Pre-PR Review Gates (Mandatory)
**Objective:** Pass automated bug, security, and clean-architecture review gates scoped strictly to the rework branch diff (`origin/dev...HEAD` / `dev...HEAD`) before opening a Draft PR.

### Execution Procedure:
> **Scope Rule:** All pre-PR reviews (`bugbot`, `security-review`, and `business-rule-review`) **must** be scoped strictly to the rework branch diff (`origin/dev...HEAD` / `dev...HEAD` — or `<base>...HEAD` if branched from another integration branch) rather than reviewing the whole repository.

1. **`bugbot` Review:** Run **`bugbot`** strictly against the rework branch diff (`origin/dev...HEAD` / `dev...HEAD`) and resolve any bugs, edge cases, or logic defects introduced or uncovered in that diff.
2. **`security-review` Review:** Run **`security-review`** strictly against the rework branch diff (`origin/dev...HEAD` / `dev...HEAD`) and resolve any security, authorization, or scope-isolation findings in that diff.
3. **`business-rule-review` Review:** Whenever the rework branch touches backend, domain, application, repository, or SQL code (for example, `com.sierradata.backend`, or client code introducing domain logic), run **`business-rule-review`** strictly against `origin/dev...HEAD` / `dev...HEAD` (never the whole repository) and resolve all findings in the diff until **0 misplaced business rules** remain.
4. **Re-Verify After Fixes:** Re-run affected tests, architecture guards, and lint checks after any review-gate fixes so the final commit is green.

## 4. Draft PR & Handoff
**Objective:** Publish a clean, traceable Draft PR containing the rework summary and deliver a complete handoff report.

### Execution Procedure:
1. **Commit & Push:** Commit all verified changes on the `rework/<issueNumber>-<short-slug>` branch with clear commit messages and push to `origin` (`git push -u origin rework/<issueNumber>-<short-slug>`).
2. **Open Draft PR:**
   - Create the PR as a **Draft PR** (`draft: true`) targeting `dev` (or the resolved integration/base branch).
   - Link the source issue in the PR description per repository conventions (for example, `Part of sierradata/com.sierradata.frontend#<N>` or `Fixes sierradata/<repo>#<N>`).
   - Include in the PR description:
     - The **Requested Fixes** and **Why Each Was Missed** summary (including any out-of-scope callouts).
     - **Fix Details** (files/components changed and verification performed).
3. **Final Handoff Report:** Report the following clearly in the final summary:
   - Draft PR URL(s), target repo(s), branch name(s), and final commit SHA(s).
   - Rework summary (requested fixes, why each was missed / out-of-scope notes, and fix details).
   - Test, typecheck, and lint summary (exact commands run and pass/fail results).
   - Review-gate summary covering **`bugbot`**, **`security-review`**, and **`business-rule-review`** outcomes.
   - Any manual follow-ups required outside the sandbox (for example, `cd ios && pod install` on Mac, native mobile builds, or environment/secret steps).
