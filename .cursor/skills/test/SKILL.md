---
name: test
description: Run tests for a specified GitHub issue number across the repositories it touches without modifying code. By default (`/test <issueNumber>`), prefers each repo's fast unit-test script (`test:unit` on frontend, `unit-test` on backend, `test` on mobile) scoped to issue test files or related changed source files (`vitest related --run` / `jest --findRelatedTests`, skipping with no full-suite fallback if none apply); with `--full` / `full`, runs full test suites (`yarn test`, `integration.tests.sh`, Playwright) across touched repos. Reports pass/fail/skipped results per repo. Use when asked to test an issue or run /test <issueNumber> [full].
model: gemini-4-hydrogen-medium
---

# Test
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable).

## 1. Trigger & Touched Repository Resolution
**Objective:** Resolve the targeted GitHub issue number, execution mode (default issue-scoped vs. `full`), and every repository the issue touches.

### Execution Procedure:
1. **Trigger & Invocation:**
   - **Default (Issue-Scoped Unit Tests):** `/test <issueNumber>`, `/test #<issueNumber>`, `test <issueNumber>`, or `test <owner/repo#issueNumber>` (for example, `/test 6582` or `/test #6582`).
   - **Full-Suite Mode (`full` flag):** `/test <issueNumber> --full`, `/test <issueNumber> full`, `/test #<issueNumber> --full`, or `/test #<issueNumber> full`.
   - Default repository when only an issue number is provided: `sierradata/com.sierradata.frontend`.
2. **Resolve Touched Repositories:** Identify every repository associated with the issue by checking:
   - The GitHub issue body, comments (including `Implementation Plan` and any linked plan gist), or synced `docs/issue-<N>-plan.md` (`Target Repositories`).
   - Linked Pull Requests or branches referencing `#<N>`.
   - Local workspace repositories with checked-out or matching `feature/*<N>*` / `rework/*<N>*` branches (ignoring retired repositories such as `nodeskeleton`).

## 2. Test Runner & Scope Resolution
**Objective:** Select the appropriate test script per repository and resolve the exact scoped vs. full command.

### Execution Procedure:
1. **Select Runner by Mode (`package.json` `"scripts"`):**
   - **Default Mode (No `full` Flag — Scoped Fast Unit Script Preferred):**
     - Prefer each repository's dedicated unit-test script so `/test` avoids full suites, Playwright E2E, or Docker `integration.tests.sh`:
       - **`com.sierradata.frontend` (or repos with `"test:unit"`):** use `yarn test:unit` (`vitest run`). Never invoke `yarn test` in default mode when `"test"` chains E2E (such as `vitest run && playwright test`).
       - **`com.sierradata.backend` (or repos with `"unit-test"`):** use `yarn unit-test` (`jest`). Never invoke `yarn test` (`integration.tests.sh`) or full `yarn integration-test` in default mode.
       - **`com.sierradata.mobile` (or unit-only repos whose `"test"` invokes a unit runner directly):** use `yarn test` (`jest`).
     - If a touched repository has no `package.json` or no qualifying unit-test script (`test:unit`, `unit-test`, or unit-only `test`), skip it and record it under **Skipped** (`no qualifying unit-test script`).
   - **Full Mode (`--full` or `full`):**
     - Reserve full suites (`yarn test`, `integration.tests.sh`, and Playwright E2E) for `--full` / `full` (or CI).
     - Target every qualifying touched repository that defines `"test"` (or `"test:unit"` / `"unit-test"` / `"integration-test"` when `"test"` is absent) and run the full suite with no file filter. If a touched repository has no runnable test scripts, skip it and record it under **Skipped**.
2. **Default Mode Scope Resolution (`<base>...HEAD`):**
   - Inspect the issue's linked Pull Requests, commits, or `feature/*<N>*` / `rework/*<N>*` branch diff against its base branch (`<base>...HEAD`) to collect both issue-created/modified test files and changed source files.
   - **When issue test files exist:** pass those explicit files to the resolved unit script (`yarn test:unit <file1> <file2> ...`, `yarn unit-test <file1> <file2> ...`, or `yarn test <file1> <file2> ...` on mobile).
   - **When only source files changed (no test files created or modified):** run related unit tests via `npx vitest related --run <changed-src-files>` (Vitest repos such as frontend) or `npx jest --findRelatedTests <changed-src-files>` / `yarn unit-test --findRelatedTests <changed-src-files>` (Jest repos such as backend/mobile).
   - **No Full-Suite Fallback:** If no issue test files or testable source files changed in a qualifying repository (or the runner finds no related tests), **do not** fall back to running the full suite; skip that repository and record it under **Skipped** (`no issue-specific or related test files to run`).

## 3. Execute Tests & Report Results
**Objective:** Run the resolved test commands across qualifying repositories without modifying code and deliver a clear pass/fail/skipped report.

### Execution Procedure:
1. **Run Tests (Read-Only):** Execute the resolved command (file-scoped / related unit tests in default mode, or full suite in `full` mode) against each qualifying repository's checked-out branch without modifying, creating, or reverting any repository files.
2. **Report Per-Repository Outcomes:** Summarize the results cleanly:
   - **Passed / Failed:** Repository name, branch checked, exact command run, exit status (`PASS` / `FAIL`), and concise test suite/case summary (with failing test names/errors on failure).
   - **Skipped:** Any touched repositories skipped because they lack a qualifying test script or (in default mode) had no issue-specific or related test files to run.
