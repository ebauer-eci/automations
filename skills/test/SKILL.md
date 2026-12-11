---
name: test
description: Run tests for a specified GitHub issue number across the repositories it touches using only `yarn test`, without modifying code. By default (`/test <issueNumber>`), runs `yarn test <file1> <file2> ...` strictly on test files created or modified for the issue (skipping with no full-suite fallback if none are found); with the `full` flag (`/test <issueNumber> --full` or `/test <issueNumber> full`), runs the full `yarn test` script across touched repos. Ignores anything not initiated with `yarn test` and reports pass/fail/skipped results per repo. Use when asked to test an issue or run /test <issueNumber> [full].
---

# Test
---

## 1. Trigger & Touched Repository Resolution
**Objective:** Resolve the targeted GitHub issue number, execution mode (default issue-scoped vs. `full`), and every repository the issue touches.

### Execution Procedure:
1. **Trigger & Invocation:**
   - **Default (Issue-Scoped):** `/test <issueNumber>`, `/test #<issueNumber>`, `test <issueNumber>`, or `test <owner/repo#issueNumber>` (for example, `/test 6582` or `/test #6582`).
   - **Full-Suite Mode (`full` flag):** `/test <issueNumber> --full`, `/test <issueNumber> full`, `/test #<issueNumber> --full`, or `/test #<issueNumber> full`.
   - Default repository when only an issue number is provided: `sierradata/com.sierradata.frontend`.
2. **Resolve Touched Repositories:** Identify every repository associated with the issue by checking:
   - The GitHub issue body, comments (including `Implementation Plan` and any linked plan gist), or synced `docs/issue-<N>-plan.md` (`Target Repositories`).
   - Linked Pull Requests or branches referencing `#<N>`.
   - Local workspace repositories with checked-out or matching `feature/*<N>*` branches (ignoring retired repositories such as `nodeskeleton`).

## 2. `yarn test` Qualification & Scope Resolution
**Objective:** Filter to repositories initiated with `yarn test` and determine the exact test command for default vs. `full` mode.

### Execution Procedure:
1. **Check `yarn test` Qualification:** In each touched repository, check for a root `package.json` containing a `"test"` script under `"scripts"` runnable via `yarn test`.
   - **Only** execute `yarn test` — ignore and never substitute other commands or test runners (for example, `yarn unit-test`, `yarn test:unit`, `yarn integration-test`, `npm test`, or SQL/native test scripts).
   - If a touched repository has no `package.json` or no `"test"` script runnable via `yarn test`, skip it and record it under **Skipped** (`no "test" script for yarn test`).
2. **Default Mode (No `full` Flag — Issue-Scoped Test Files Only):**
   - For each qualifying repository, inspect the issue's linked Pull Requests, commits, or `feature/*<N>*` branch diff against its base branch (`<base>...HEAD`) to list all test files created or modified for `#<N>`.
   - **No Full-Suite Fallback:** If no test files were created or modified for the issue in a qualifying repository, **do not** run the full `yarn test` suite; skip that repository and record it under **Skipped** (`no issue-specific test files created or modified`).
3. **Full Mode (`--full` or `full`):**
   - Target every qualifying touched repository and run the full `yarn test` script (no file filter).

## 3. Execute `yarn test` & Report Results
**Objective:** Run `yarn test` across qualifying repositories without modifying code and deliver a clear pass/fail/skipped report.

### Execution Procedure:
1. **Run `yarn test` (Read-Only):** Execute the resolved command (`yarn test <file1> <file2> ...` in default mode, or `yarn test` in `full` mode) against each qualifying repository's checked-out branch without modifying, creating, or reverting any repository files.
2. **Report Per-Repository Outcomes:** Summarize the results cleanly:
   - **Passed / Failed:** Repository name, branch checked, exact command run (`yarn test <file1> <file2> ...` or `yarn test`), exit status (`PASS` / `FAIL`), and concise test suite/case summary (with failing test names/errors on failure).
   - **Skipped:** Any touched repositories skipped because they do not use `yarn test` or (in default mode) had no test files created or modified for the issue.
