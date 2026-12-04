---
name: build
description: Build a Ready implementation plan for a GitHub issue or synced Bolt Enterprise plan across target repositories on feature/ branches, enforcing repo architecture rules, running targeted tests and lint, passing mandatory pre-PR review gates (bugbot, security-review, business-rule-review), and opening a Draft PR. Use when asked to build or implement an issue or implementation plan (e.g., "/build <issueNumber>", "build <issueNumber>", or "build <plan>").
---

# Build
---

## 1. Trigger & Pre-Flight
**Objective:** Verify plan readiness, resolve target repositories and base branches, and isolate work on clean `feature/` branches before writing code.

### Execution Procedure:
1. **Trigger Scope:** Activate when asked to build or implement an issue or implementation plan (for example, `/build <issueNumber>`, `build <issueNumber>`, or `build <plan>`).
2. **Locate & Verify Plan:**
   - Locate the synced plan in the **Bolt Enterprise** project store (`docs/issue-<N>-plan.md`) or the corresponding GitHub `Implementation Plan` comment (keeping both in parity if one was recently updated).
   - Verify the recorded `plan-rules` / `plan-review` decision state is `Ready`.
   - If the state is `Incomplete` (or `Not Ready` / `Stale`), **stop immediately** before editing any code and surface the open `[GAP-*]` blockers (or missing contracts/approvals) for resolution.
3. **Resolve Repos, Base Branches & Branch Creation:**
   - Identify every target repository and the execution/merge order specified in the plan (for example, `com.sierradata.backend` before `com.sierradata.frontend` / `com.sierradata.mobile`, ignoring `nodeskeleton`).
   - Determine the base branch for each repo (`dev`, repo default branch, or a stacked parent PR's `feature/...` branch when building on an unmerged upstream PR).
   - Create and check out a `feature/<short-slug>` branch off the resolved base branch (for example, `feature/issue-<N>-<short-slug>`). **Never** commit directly to `dev` and **never** use a `cursor/` branch prefix.

## 2. Implementation & Local Verification
**Objective:** Implement all planned tasks cleanly within repository architecture boundaries and prove local correctness before review gates run.

### Execution Procedure:
1. **Execute Tasks in Order:** Implement `[TASK-01..N]` sequentially or in strict dependency order, verifying each task's acceptance criteria and producer/consumer contracts against the real codebases.
2. **Enforce Repository Rules:**
   - In **`com.sierradata.backend`**: follow `.cursor/rules/` and `.cursor/skills/v2-endpoint/SKILL.md` — keep all domain allowlists, invariants, validation rules, default status initialization, and state transitions in `domain2`/`domain` (never in `application2`/`application` use cases); keep `Pg*Repository` classes thin (scoped SQL + 1:1 reconstitution, `SystemStatusMapper`, `PgAuditedWriter`); never encode domain fallback heuristics in `Pg*Queries` SQL projections; use `z.strictObject` DTOs and co-located `*ResponseMapper`s; never cite `SQL-Generator` paths in code, comments, tests, or docs.
   - In **`com.sierradata.frontend` / `com.sierradata.mobile`**: adhere to each repo's `.cursor/rules/`, keep authoritative business rules on the backend, and match verified API contracts.
3. **Run Targeted Tests & Lint:**
   - Run repo-appropriate checks for all touched files before moving to review gates (for example, in backend: `yarn check-v2-strict`, `yarn lint-v2`, and targeted `yarn unit-test` / integration tests; in frontend/mobile: `yarn lint` and `yarn test:unit` / `yarn test`).
   - Fix every test, typecheck, and lint failure before proceeding.

## 3. Standard Pre-PR Review Gates (Mandatory)
**Objective:** Pass automated bug, security, and clean-architecture review gates against the branch diff before opening a PR.

### Execution Procedure:
1. **`bugbot` Review:** Run **`bugbot`** against the branch diff (`<base>...HEAD`) and resolve any bugs, edge cases, or logic defects found.
2. **`security-review` Review:** Run **`security-review`** against the branch diff (`<base>...HEAD`) and resolve any security, authorization, or scope-isolation findings.
3. **`business-rule-review` Review:** Whenever touching backend, domain, application, repository, or SQL code (for example, `com.sierradata.backend`, or client code introducing domain logic), run **`business-rule-review`** against `<base>...HEAD` and resolve all findings until **0 misplaced business rules** remain.
4. **Re-Verify After Fixes:** Re-run affected tests, architecture guards, and lint checks after any review-gate fixes so the final commit is green.

## 4. Draft PR & Handoff
**Objective:** Publish clean, traceable Draft PRs and deliver a complete execution summary.

### Execution Procedure:
1. **Commit & Push:** Commit all verified changes on the `feature/<short-slug>` branch with clear commit messages and push to `origin` (`git push -u origin feature/<short-slug>`).
2. **Open Draft PR:**
   - Create the PR as a **Draft PR** (`draft: true`) by default unless explicitly instructed otherwise.
   - Set `base_branch` to the target base branch (or parent PR branch) and set `stack_on` when stacked on an unmerged parent PR.
   - Link the source issue in the PR description per repository conventions (for example, `Part of sierradata/com.sierradata.frontend#<N>` for multi-repo work or `Fixes sierradata/<repo>#<N>` when closing the issue directly).
3. **Final Handoff Report:** Report the following clearly in the final summary:
   - Draft PR URL(s), target repo(s), branch name(s), and final commit SHA(s).
   - Test, typecheck, and lint summary (exact commands run and pass/fail results).
   - Review-gate summary covering **`bugbot`**, **`security-review`**, and **`business-rule-review`** outcomes.
   - Any manual follow-ups required outside the sandbox (for example, `cd ios && pod install` on Mac, native mobile builds, or environment/secret steps).
