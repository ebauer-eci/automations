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
     - Prefer each repository's dedicated unit-test script with non-interactive, fail-fast, and force-exit flags so `/test` avoids hung watchers, full suites, Playwright E2E, or Docker `integration.tests.sh`:
       - **`com.sierradata.frontend` (or repos with `"test:unit"`):** use `yarn test:unit --bail=1` (`vitest run`) or `npx vitest related --run --bail=1`. Never invoke `yarn test` in default mode when `"test"` chains E2E (such as `vitest run && playwright test`). *(Note: `com.sierradata.frontend`'s `.husky/pre-push` hook also runs full `vitest run` on `git push`, so any push step must use a bounded timeout and a 2-attempt retry cap.)*
       - **`com.sierradata.backend` (or repos with `"unit-test"`):** **never** invoke bare `npx jest --findRelatedTests`; always use `yarn unit-test -- --watchAll=false --bail=1 --forceExit ...` (and `yarn integration-test -- --bail=1 --forceExit <specific-test-files>` only for targeted DB/route integration runs). Never invoke `yarn test` (`integration.tests.sh`) or full `yarn integration-test` in default mode.
       - **`com.sierradata.mobile` (or unit-only repos whose `"test"` invokes a unit runner directly):** use `yarn test --watchAll=false --bail=1 --forceExit <test-files>` or `npx jest --watchAll=false --bail=1 --forceExit --findRelatedTests <changed-src-files>`.
     - If a touched repository has no `package.json` or no qualifying unit-test script (`test:unit`, `unit-test`, or unit-only `test`), skip it and record it under **Skipped** (`no qualifying unit-test script`).
   - **Full Mode (`--full` or `full`):**
     - Reserve full suites (`yarn test`, `integration.tests.sh`, and Playwright E2E) for `--full` / `full` (or CI).
     - Target every qualifying touched repository that defines `"test"` (or `"test:unit"` / `"unit-test"` / `"integration-test"` when `"test"` is absent) and run the full suite with no file filter. If a touched repository has no runnable test scripts, skip it and record it under **Skipped**.
2. **Default Mode Scope Resolution (`<base>...HEAD`) & `<changed-files>` Filtering:**
   - Inspect the issue's linked Pull Requests, commits, or `feature/*<N>*` / `rework/*<N>*` branch diff against its base branch (`<base>...HEAD`) to collect both issue-created/modified test files and changed source files.
   - **Explicit Test Files First:** When issue test files exist, pass those explicit `<test-files>` directly to the resolved unit script (`timeout 90s yarn test:unit --bail=1 <test-files>` on frontend, `timeout 90s yarn unit-test -- --watchAll=false --bail=1 --forceExit <test-files>` on backend, or `timeout 90s yarn test --watchAll=false --bail=1 --forceExit <test-files>` on mobile) — do **not** pass `--passWithNoTests` when explicit test files are expected to run.
   - **Filtered Related Tests (When Only Source Files Changed):** Before invoking `--findRelatedTests` / `vitest related`, filter `<changed-files>` to skip non-code files (docs, JSON/YAML config, lockfiles, assets) and wide `index.js` barrel re-exports, then run `timeout 90s npx vitest related --run --bail=1 <changed-src-files>` (frontend), `timeout 90s yarn unit-test -- --watchAll=false --bail=1 --forceExit --findRelatedTests <changed-src-files>` (backend — never bare `npx jest --findRelatedTests`), or `timeout 90s npx jest --watchAll=false --bail=1 --forceExit --findRelatedTests <changed-src-files>` (mobile). Allow `--passWithNoTests` on ad-hoc related-test runs only.
   - **No Full-Suite Fallback:** If no issue test files or testable source files remain after filtering in a qualifying repository (or the runner finds no related tests), **do not** fall back to running the full suite; skip that repository and record it under **Skipped** (`no issue-specific or related test files to run`).

## 3. Execute Tests, Hang Triage & Report Results
**Objective:** Run the resolved test commands with bounded timeouts across qualifying repositories without modifying code and deliver a clear pass/fail/skipped report.

### Execution Procedure:
1. **Run Tests With Bounded Timeouts (Read-Only):** Execute the resolved command (`timeout 90s` for unit runs, `timeout 180s` for targeted integration runs via `yarn integration-test -- --bail=1 --forceExit <specific-test-files>`) against each qualifying repository's checked-out branch without modifying, creating, or reverting any repository files.
2. **Hang Triage & 2-Attempt Retry Cap:** If a unit or targeted integration command times out or hangs:
   - Run a single diagnostic pass on the suspected file with `timeout 30s yarn unit-test -- --runInBand --detectOpenHandles <file>` (on `com.sierradata.backend`) or `timeout 30s npx jest --runInBand --detectOpenHandles <file>` (on Jest repos) to identify leaked timers, intervals, or unclosed DB/HTTP clients.
   - Enforce a **2-attempt retry cap** on hung/timed-out runs — never loop indefinitely. Report the open-handle diagnostics and leaked timers/clients in the failure summary so the caller (or `/build`) can fix them.
3. **Report Per-Repository Outcomes:** Summarize the results cleanly:
   - **Passed / Failed:** Repository name, branch checked, exact command run, exit status (`PASS` / `FAIL` / `TIMEOUT`), and concise test suite/case summary (with failing test names/errors or `--detectOpenHandles` findings on failure/timeout).
   - **Skipped:** Any touched repositories skipped because they lack a qualifying test script or (in default mode) had no issue-specific or related test files to run.
