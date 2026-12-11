---
name: plan
description: Author implementation plans for a specified GitHub assignment (/plan <issueNumber>), the past week's assignments (/plan), or rework feedback comments (/plan rework <issueNumber(s)>) using project rules and skills (plan-rules, plan-review, spec-rules, spec-review). Publishes standard plans as GitHub issue comments + Bolt Enterprise docs/tasks with Ready/Incomplete labels, and publishes rework plans in a new Draft PR on a rework/ branch.
---

# Plan
---

## 1. Trigger, Mode & Scope Resolution
**Objective:** Determine whether this is a standard plan run (`/plan` or `/plan <issueNumber>`) or a rework plan run (`/plan rework <issueNumber(s)>`) and resolve target issues.

### Execution Procedure:
1. **Standard Plan Mode:**
   - **Single Assignment:** `/plan <issueNumber>`, `plan <issueNumber>`, or `plan <owner>/<repo>#<issueNumber>` — targets that specific GitHub issue (default repo: `sierradata/com.sierradata.frontend`).
   - **Weekly Batch (No Issue Specified):** `/plan` — queries open issues from the last 7 days (`created` or `updated` within the past week) and plans each assignment that does not yet have an up-to-date `Implementation Plan` comment.
2. **Rework Plan Mode:**
   - **Trigger:** `/plan rework <issueNumber(s)>`, `/plan rework #<issueNumber>`, `/plan rework 6483 6484`, `/plan rework #6483, #6484`, or `plan rework <owner>/<repo>#<issueNumber>`.
   - Default repository when only issue numbers are provided: `sierradata/com.sierradata.frontend`.
   - Parse and deduplicate all specified issue numbers in order.

## 2. Rework Feedback Identification (Rework Plan Mode Only)
**Objective:** Inspect the source issue's comment history and linked PRs to isolate unaddressed rework feedback before forming a plan.

### Execution Procedure:
1. **Fetch Issue Context & History:** For each target issue, fetch the GitHub issue (`title`, `body`, `labels`, `assignees`, linked PRs/branches, and **all comments**), load any existing `Implementation Plan` comment(s) and/or synced `docs/issue-<N>-plan.md`, and inspect recent linked PRs/commits to understand what was already implemented or merged.
2. **Identify Actionable Rework Comments:** Scan comments chronologically to identify unaddressed rework feedback (QA findings, tester checklists, review notes, or post-build/post-APK feedback comments). Exclude purely informational build/APK link comments unless they frame feedback, and distinguish items already resolved by prior merged rework PRs from open items.
   - If **no unaddressed rework feedback comment** is present on an issue, **stop immediately** before creating any branch or Draft PR and report the comments found clearly.
3. **Summarize Requested Fixes & Root Causes:** For each issue, document:
   - **Source Comment(s):** Comment ID/URL, author, and timestamp.
   - **Requested Fixes:** An itemized list of every fix requested in the rework feedback.
   - **Why Each Was Missed:** A plain-language explanation per item (*missed requirement*, *edge case*, *wrong assumption*, or explicitly ***out of scope*** relative to the original `Implementation Plan` — calling out out-of-scope items clearly while still planning them).

## 3. Rule- & Skill-Guided Plan Authoring
**Objective:** Produce a compliant, cross-repo implementation plan grounded in verified codebases and governance rules without modifying application code.

### Execution Procedure:
1. **Apply Design Governance:** Apply `spec-rules` and `spec-review` alongside `plan-rules` and `plan-review` in `Suggest` / `Draft` autonomy mode (**never** edit application source code during `/plan` or `/plan rework`).
2. **Verify Reality First:** Audit existing schemas, backend OpenAPI/routes, and client caches/APIs across affected repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`; ignoring `nodeskeleton`) before proposing contracts or tasks; never invent unverified endpoints.
3. **Structure for Mechanical Review (`plan-rules` / `plan-review`):**
   - Include the **Audited Codebase Baseline** and, in Rework Plan Mode, the **Identified Rework Feedback & Root-Cause Summary**.
   - List any open `[GAP-*]` / `Blocker #*` items (zero `TODO`/`TBD`/`WIP` placeholders).
   - Extract explicit requirement IDs (`[REQ-xx]` / `[NFR-xx]`) and map them to discrete tasks (`[TASK-xx]`) via a bi-directional traceability matrix (no self-reported percentage completeness scores).
   - Document cross-repo producer/consumer seams and safe merge/deployment ordering (`sqlgen` → `com.sierradata.backend` → `com.sierradata.frontend` / `com.sierradata.mobile`).
   - Attach deterministic acceptance criteria and automated test coverage (or explicit exception note) to every task.
   - Record a formal `plan-rules` decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`).

## 4. Publication & Delivery
**Objective:** Publish standard plans on the source issue + Bolt Enterprise, or publish rework plans in a new Draft PR on a clean `rework/` branch.

### Execution Procedure:
1. **Standard Plan Mode (`/plan` or `/plan <issueNumber>`):**
   - **GitHub Issue Publication:** Post the completed plan as a comment on the corresponding GitHub issue whose title / first Markdown heading begins with `Implementation Plan` (for example, `# Implementation Plan: <Issue Title>`).
   - **Bolt Enterprise Delivery:** Save each plan in the **Bolt Enterprise** project store under `docs/issue-<number>-plan.md` (or update the existing linked `docs/` file if already tracked), keeping it in sync with the GitHub `Implementation Plan` comment, and create or update (without duplicating) the corresponding **For Review** task linking the `docs/` file and recording the `plan-rules` / `plan-review` verdict in `internal_notes`.
   - **Readiness Labeling & Project Tagging:**
     - **`Ready` Verdict:** Apply the `Ready` label to the GitHub issue (removing `Incomplete` if present) and apply the `ready` tag in **Bolt Enterprise**.
     - **`Incomplete` / `FAIL` Verdict:** Apply the `Incomplete` label to the GitHub issue (removing `Ready` if present) and apply the `incomplete` tag in **Bolt Enterprise**.
2. **Rework Plan Mode (`/plan rework <issueNumber(s)>`):**
   - **Resolve Target Repos, Base Branches & Branch Creation:**
     - Identify every target repository and dependency order (for example, `com.sierradata.backend` before `com.sierradata.frontend` / `com.sierradata.mobile`, ignoring `nodeskeleton`).
     - Determine the base branch (`dev`, or the repo's default integration branch).
     - Create and check out `rework/<issue-number>-<short-slug>` (or `rework/<issue1>-<issue2>` / `rework/<primary-issue>-and-more` when grouping overlapping issues in the same repo) off the resolved base branch. **Never** commit directly to `dev` and **never** use a `cursor/` branch prefix.
   - **Commit Plan File & Open New Draft PR:**
     - Write the rework implementation plan to `docs/rework-<issue-number>-plan.md` (or `docs/rework-<issue1>-<issue2>-plan.md` when grouped), headed by `# Rework Implementation Plan: <Issue Title> (#<N>)`.
     - Commit the plan file on the `rework/...` branch and push to `origin` (`git push -u origin <branch>`).
     - Open a **new Draft PR** (`draft: true`) targeting `dev` (or the resolved base branch) in each affected target repository:
       - Title: `plan(rework): <short summary> (#<N>)`
       - Body: Link the source issue (`Part of <owner>/<repo>#<N>` or `Fixes <owner>/<repo>#<N>`) and source rework comment URL(s), and include the full **Rework Implementation Plan** (Identified Rework Feedback, Why Each Was Missed / out-of-scope callouts, Audited Codebase Baseline, `[GAP-*]` blockers, `[REQ-xx]` ↔ `[TASK-xx]` traceability matrix, cross-repo ordering, acceptance criteria, test coverage, and `plan-rules` decision state).
       - *(When `/build rework` later implements on that branch, clean up the transient `docs/rework-*.md` plan file if the target repo does not retain per-issue plan files in `docs/`.)*
   - **Readiness Labeling & Project Sync (When Applicable):**
     - Sync the rework plan verdict into **Bolt Enterprise** (`docs/issue-<number>-rework-plan.md` / tracker task) when tracked, and update the source GitHub issue labels (`Ready` or `Incomplete`) to match the `plan-rules` decision state.
