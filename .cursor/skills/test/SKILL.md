---
name: test
description: Run issue-scoped tests for a specified GitHub issue number across the repositories it touches using only `yarn test <file1> <file2> ...` on test files created or modified for that issue (without falling back to the full suite), ignoring anything not initiated with `yarn test`, and report pass/fail/skipped results per repo without modifying code. Use when asked to test an issue or run /test <issueNumber> (e.g., "/test 6582" or "/test #6582").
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

## 2. Issue-Scoped Test File Resolution & `yarn test` Filter
**Objective:** Identify only the test files created or modified for the issue in qualifying `yarn test` repositories, without falling back to the full suite.

### Execution Procedure:
1. **Check `yarn test` Qualification:** In each touched repository, check for a root `package.json` containing a `"test"` script under `"scripts"` runnable via `yarn test`.
   - **Only** execute `yarn test` — ignore and never substitute other commands or test runners (for example, `yarn unit-test`, `yarn test:unit`, `yarn integration-test`, `npm test`, or SQL/native test scripts).
   - If a touched repository has no `package.json` or no `"test"` script runnable via `yarn test`, skip it and record it under **Skipped** (`no "test" script for yarn test`).
2. **Resolve Issue-Specific Test Files:** For each qualifying repository, inspect the issue's linked Pull Requests, commits, or `feature/*<N>*` branch diff against its base branch (`<base>...HEAD`) to list all test files created or modified for `#<N>`.
3. **No Full-Suite Fallback:** If no test files were created or modified for the issue in a qualifying repository, **do not** run the full `yarn test` suite; skip that repository and record it under **Skipped** (`no issue-specific test files created or modified`).

## 3. Execute Scoped `yarn test` & Report Results
**Objective:** Run `yarn test <file1> <file2> ...` across qualifying repositories without modifying code and deliver a clear pass/fail/skipped report.

### Execution Procedure:
1. **Run Scoped `yarn test` (Read-Only):** In each repository with issue-specific test files, execute `yarn test <file1> <file2> ...` against the issue's checked-out branch without modifying, creating, or reverting any repository files.
2. **Report Per-Repository Outcomes:** Summarize the results cleanly:
   - **Passed / Failed:** Repository name, branch checked, exact command run (`yarn test <file1> <file2> ...`), exit status (`PASS` / `FAIL`), and concise test suite/case summary (with failing test names/errors on failure).
   - **Skipped:** Any touched repositories skipped because they do not use `yarn test` or had no test files created or modified for the issue.
