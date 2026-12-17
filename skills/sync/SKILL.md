---
name: sync
description: Pull in the latest Implementation Plan comments from open GitHub issues assigned to the current user (or a specific issue via "/sync <issueNumber>"), save/refresh the plan files, evaluate each plan against plan-rules and plan-review, sync For Review tasks and readiness tags without duplicates, and report synced plans with their review verdicts. Use when asked to sync plans, run /sync, or run /sync <issueNumber>.
model: gemini-4-hydrogen-medium
---

# Sync
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable).

## 1. User Resolution & Issue Discovery
**Objective:** Identify the current GitHub user and resolve which assigned open issues have `Implementation Plan` comments to import or refresh.

### Execution Procedure:
1. **Trigger & Invocation:**
   - **Batch Sync (`/sync` or `sync`):** Pull in the latest `Implementation Plan` comments from all open GitHub issues assigned to the current user, skipping issues already synced/tracked.
   - **Targeted Sync (`/sync <issueNumber>` or `sync <owner/repo#issueNumber>`):** Sync or refresh a specific issue's latest `Implementation Plan` comment directly (default repo: `sierradata/com.sierradata.frontend` when only an issue number is provided).
2. **Resolve Current GitHub User:** Determine the authenticated GitHub login via `gh api user --jq .login` or GitHub MCP `get_me`.
3. **Fetch Target Issues:**
   - **Batch mode:** Query open issues assigned to the resolved user (`assignee:<login>`) in `sierradata/com.sierradata.frontend` (or an explicitly specified repo/workspace), inspect issue comments for headings starting with `Implementation Plan`, and skip issues already tracked in the **Bolt Enterprise** project (`for-review`, `in-progress`, `queued`, `done`, or `canceled`) or already synced with an identical up-to-date plan.
   - **Targeted mode:** Fetch the specified issue and its comments directly, even if it is already tracked, so its local plan file and verdict can be refreshed without creating a duplicate task.

## 2. Plan Extraction & Local Storage
**Objective:** Persist the latest `Implementation Plan` for each selected issue into a verified local plan file and keep synced plans in parity with GitHub.

### Execution Procedure:
1. **Extract Latest Plan:** Locate the most recent comment on each target issue whose heading begins with `Implementation Plan` (for example, `# Implementation Plan: <Issue Title>`). If no `Implementation Plan` comment exists, report the issue as un-planned and skip creating a plan file.
   - **Linked Plan Gist (Preferred):** When the comment links a GitHub Gist (`https://gist.github.com/...`), fetch the full plan Markdown from that gist (`gh gist view <gistId-or-url> --raw` or `gh api gists/<gistId>`).
   - **Legacy Inline Fallback:** Only if the `Implementation Plan` comment has no linked gist and embeds the plan directly, extract the plan body from the comment itself.
2. **Save or Refresh Plan File & Maintain Gist Parity:**
   - In the **Bolt Enterprise** Cursor project store, save the extracted plan to `docs/issue-<number>-plan.md` (or update the existing linked `docs/` plan file on targeted refresh).
   - If `docs/issue-<number>-plan.md` is updated locally during a refresh/re-evaluation so it differs from GitHub, update the linked secret GitHub Gist (`gh gist edit <gistId> --filename issue-<number>-plan.md <planFile>`, or create a new secret gist if none exists / existing is not editable) and keep the issue comment's gist link, verdict summary, and the issue description's `1.) Design` `Implementation Plan` link in sync so there are never two diverging plans.
   - Verify the saved `docs/` file exists on disk before linking it in any tracker task.

## 3. Governance Evaluation (`plan-rules` & `plan-review`)
**Objective:** Mechanically audit every synced plan against project governance rules before reporting or queuing it for build.

### Execution Procedure:
1. **Apply Review Rules & Skills:** Evaluate each synced plan against `plan-rules` and `plan-review` (and `spec-rules`/`spec-review` where open spec gaps are referenced):
   - Verify bi-directional `[REQ-xx]` ↔ `[TASK-xx]` traceability (reject self-reported completeness percentages).
   - Check cross-repo producer/consumer seams and merge/deployment ordering (`schema/DB → service API → mocks/client UI`).
   - Verify deterministic acceptance criteria and automated test coverage (or approved exception notes) for every task.
2. **Determine Verdict:** Record the formal decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`) and enumerate any open `[GAP-*]` blockers preventing `Ready` status.

## 4. Project Tracker Sync & Reporting
**Objective:** Sync each reviewed plan into the project board without duplicates and report all verdicts clearly.

### Execution Procedure:
1. **Create or Update Tracker Task:**
   - For newly synced issues in **Bolt Enterprise**, create a **For Review** (`for-review`) task linking the saved `docs/issue-<number>-plan.md` file, recording the `plan-rules` / `plan-review` verdict (and secret gist URL when present) in `internal_notes`, and applying the matching readiness tag (`ready` or `incomplete`).
   - For targeted refreshes of already-tracked issues, update the existing task's `internal_notes` (including any updated gist URL) and readiness tag instead of creating a duplicate task.
2. **Report Synced Plans & Verdicts:** Summarize every synced or refreshed issue (issue link, saved `docs/` file path, `plan-rules` / `plan-review` decision state, any open blockers, and any skipped already-synced or un-planned issues).
