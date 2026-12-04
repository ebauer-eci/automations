---
name: test
description: Run tests for a specified GitHub issue number across the repositories it touches using only `yarn test`, ignoring any repository or test setup not initiated with `yarn test`, and report pass/fail results per repo without modifying code. Use when asked to test an issue or run /test <issueNumber> (e.g., "/test 6582" or "/test #6582").
---

# Test
---

## 1. Trigger & Touched Repository Resolution
**Objective:** Resolve the targeted GitHub issue number and identify every repository the issue touches.

### Execution Procedure:
1. **Trigger & Invocation:** Activate when asked to run tests for an issue (for example, `/test 6582`, `/test #6582`, `test 6582`, or `test <owner/repo#issueNumber>`; default repo: `sierradata/com.sierradata.frontend` when only an issue number is provided).
2. **Resolve Touched Repositories:** Identify every repository associated with the issue by checking:
   - The GitHub issue body, comments (including `Implementation Plan`), or synced `docs/issue-<N>-plan.md` (`Target Repositories`).
   - Linked Pull Requests or branches referencing `#<N>`.
   - Local workspace repositories with checked-out or matching `feature/*<N>*` branches (ignoring retired repositories such as `nodeskeleton`).

## 2. `yarn test` Qualification Filter
**Objective:** Run only repositories whose tests are initiated with `yarn test`, ignoring everything else.

### Execution Procedure:
1. **Inspect Each Touched Repository:** Check for a root `package.json` containing a `"test"` script under `"scripts"` (or verify `yarn test` is the configured test entrypoint).
2. **Ignore Non-`yarn test` Targets:**
   - **Only** execute `yarn test`.
   - Ignore and never substitute other commands or test runners (for example, `yarn unit-test`, `yarn test:unit`, `yarn integration-test`, `npm test`, or SQL/native test scripts).
   - If a touched repository has no `package.json` or no `"test"` script runnable via `yarn test`, skip it cleanly and record it under **Skipped** (for example, `no "test" script for yarn test`).

## 3. Execute `yarn test` & Report Results
**Objective:** Run `yarn test` across every qualifying repository without modifying code and deliver a clear pass/fail report.

### Execution Procedure:
1. **Run `yarn test` (Read-Only):** In each qualifying repository, execute `yarn test` against the issue's checked-out branch without modifying, creating, or reverting any repository files.
2. **Report Per-Repository Outcomes:** Summarize the results cleanly:
   - **Passed / Failed:** Repository name, branch checked, exact command (`yarn test`), exit status (`PASS` / `FAIL`), and concise test suite/case summary (with failing test names/errors on failure).
   - **Skipped:** Any touched repositories ignored because they are not initiated with `yarn test`.
