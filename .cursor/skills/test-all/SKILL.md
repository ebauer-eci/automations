---
name: test-all
description: Run the full `yarn test` suite across every repository touched by a specified GitHub issue number, skipping anything not initiated with `yarn test`, and report pass/fail/skipped results per repo without modifying code. Use when asked to run all tests for an issue or run /test-all <issueNumber> (e.g., "/test-all 6582" or "/test-all #6582").
---

# Test All
---

## 1. Trigger & Touched Repository Resolution
**Objective:** Resolve the targeted GitHub issue number and identify every repository the issue touches.

### Execution Procedure:
1. **Trigger & Invocation:** Activate when asked to run the full test suite for an issue's touched repositories (for example, `/test-all 6582`, `/test-all #6582`, `test-all 6582`, or `test-all <owner/repo#issueNumber>`; default repo: `sierradata/com.sierradata.frontend` when only an issue number is provided).
2. **Resolve Touched Repositories:** Identify every repository associated with the issue by checking:
   - The GitHub issue body, comments (including `Implementation Plan`), or synced `docs/issue-<N>-plan.md` (`Target Repositories`).
   - Linked Pull Requests or branches referencing `#<N>`.
   - Local workspace repositories with checked-out or matching `feature/*<N>*` branches (ignoring retired repositories such as `nodeskeleton`).

## 2. `yarn test` Qualification Filter
**Objective:** Run only touched repositories whose tests are initiated with `yarn test`, ignoring everything else.

### Execution Procedure:
1. **Inspect Each Touched Repository:** Check for a root `package.json` containing a `"test"` script under `"scripts"` runnable via `yarn test`.
2. **Ignore Non-`yarn test` Targets:**
   - **Only** execute `yarn test`.
   - Ignore and never substitute other commands or test runners (for example, `yarn unit-test`, `yarn test:unit`, `yarn integration-test`, `npm test`, or SQL/native test scripts).
   - If a touched repository has no `package.json` or no `"test"` script runnable via `yarn test`, skip it cleanly and record it under **Skipped** (`no "test" script for yarn test`).

## 3. Execute Full `yarn test` & Report Results
**Objective:** Run the full `yarn test` suite in every qualifying touched repository without modifying code and deliver a clear pass/fail/skipped report.

### Execution Procedure:
1. **Run Full `yarn test` (Read-Only):** In each qualifying repository, execute `yarn test` against the issue's checked-out branch without modifying, creating, or reverting any repository files.
2. **Report Per-Repository Outcomes:** Summarize the results cleanly:
   - **Passed / Failed:** Repository name, branch checked, exact command (`yarn test`), exit status (`PASS` / `FAIL`), and concise test suite/case summary (with failing test names/errors on failure).
   - **Skipped:** Any touched repositories ignored because they are not initiated with `yarn test`.
