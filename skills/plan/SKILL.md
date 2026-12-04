---
name: plan
description: Author implementation plans for a specified GitHub assignment number or the past week's assignments using project rules and skills (plan-rules, plan-review, spec-rules, spec-review), post each plan as a GitHub issue comment headed with "Implementation Plan", sync it into the Bolt Enterprise Cursor project, and apply ready/incomplete labels and project tags from the analysis verdict. Use when asked to plan an issue, plan the week's assignments, or generate and publish an Implementation Plan.
---

# Plan
---

## 1. Assignment Intake & Scope Resolution
**Objective:** Resolve which GitHub assignments need implementation plans.

### Execution Procedure:
1. **Single Assignment:** When an assignment (GitHub issue) number is provided, target that specific issue (default repo: `sierradata/com.sierradata.frontend`).
2. **Weekly Batch (No Issue Specified):** When no assignment number is given, query open issues from the last 7 days (`created` or `updated` within the past week) and plan each assignment that does not yet have an up-to-date `Implementation Plan` comment.

## 2. Rule- & Skill-Guided Plan Authoring
**Objective:** Produce a compliant, cross-repo implementation plan grounded in verified codebases and governance rules.

### Execution Procedure:
1. **Apply Design Governance:** Load and follow the rules and skills in `rules/` and `skills/` — specifically `spec-rules`, `spec-review`, `plan-rules`, and `plan-review`.
2. **Verify Reality First:** Audit existing schemas, backend OpenAPI/routes, and client caches/APIs across affected repositories before proposing contracts or tasks; never invent unverified endpoints.
3. **Structure for Mechanical Review (`plan-rules` / `plan-review`):**
   - Extract explicit requirement IDs (`[REQ-xx]`) and map them to discrete tasks (`[TASK-xx]`) via a bi-directional traceability matrix (no self-reported percentage completeness scores).
   - Document cross-repo producer/consumer seams and safe merge/deployment ordering (schema/DB → service API → mocks/client UI).
   - Attach deterministic acceptance criteria and automated test coverage (or explicit exception note) to every task.
   - Remain in `Suggest`/`Draft` autonomy mode and record a formal `plan-rules` decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`).

## 3. GitHub Issue Publication
**Objective:** Publish each implementation plan directly on its source GitHub issue.

### Execution Procedure:
1. Post the completed plan as a comment on the corresponding GitHub issue.
2. Ensure the comment's title / first Markdown heading begins with `Implementation Plan` (for example, `# Implementation Plan: <Issue Title>`).

## 4. Bolt Enterprise Cursor Project Delivery
**Objective:** Ensure every resulting plan lands in the **Bolt Enterprise** Cursor project for review and execution tracking.

### Execution Procedure:
1. Save each plan in the **Bolt Enterprise** project store under `docs/issue-<number>-plan.md` (or update the existing linked `docs/` file if already tracked), keeping it in sync with the GitHub `Implementation Plan` comment.
2. Create (or update, without duplicating) the corresponding **For Review** task in the **Bolt Enterprise** project tracker, linking the `docs/` plan file and recording the `plan-rules` / `plan-review` verdict in `internal_notes` (e.g., via the `sync plans` workflow).

## 5. Readiness Labeling & Project Tagging
**Objective:** Sync the combined spec and plan analysis verdict to GitHub issue labels and **Bolt Enterprise** project task tags.

### Execution Procedure:
1. **`Ready` Verdict:** When both the `spec-rules`/`spec-review` and `plan-rules`/`plan-review` checks result in `Ready`, apply the `ready` label to the GitHub issue (removing `incomplete` if present) and apply the `ready` tag to the task in the **Bolt Enterprise** Cursor project.
2. **`Incomplete` / `FAIL` Verdict:** When the analysis results in `Incomplete` (or `FAIL`), apply the `incomplete` label to the GitHub issue (removing `ready` if present) and apply the `incomplete` tag to the task in the **Bolt Enterprise** Cursor project.
