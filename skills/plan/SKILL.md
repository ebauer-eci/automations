---
name: plan
description: Author implementation plans for a specified GitHub assignment number or the past week's assignments using project rules and skills (plan-rules, plan-review, spec-rules, spec-review), publish each plan as a secret GitHub Gist and link that gist in a concise GitHub issue comment headed with "Implementation Plan" (updating any existing plan gist/comment rather than posting the full plan inline) plus the issue description's "1.) Design" checklist, sync it into the Bolt Enterprise Cursor project, and apply Ready/Incomplete labels and project tags from the analysis verdict. Use when asked to plan an issue, plan the week's assignments, or generate and publish an Implementation Plan.
model: gemini-4-hydrogen-medium
---

# Plan
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable).

## 1. Assignment Intake & Scope Resolution
**Objective:** Resolve which GitHub assignments need implementation plans.

### Execution Procedure:
1. **Single Assignment:** When an assignment (GitHub issue) number is provided, target that specific issue (default repo: `sierradata/com.sierradata.frontend`).
2. **Weekly Batch (No Issue Specified):** When no assignment number is given, query open issues from the last 7 days (`created` or `updated` within the past week) and plan each assignment that does not yet have an up-to-date `Implementation Plan` comment (and linked plan gist).

## 2. Rule- & Skill-Guided Plan Authoring
**Objective:** Produce a compliant, cross-repo implementation plan grounded in verified codebases and governance rules.

### Execution Procedure:
1. **Apply Design Governance:** Apply the `spec-rules` and `plan-rules` rules alongside the `spec-review` and `plan-review` skills. If the issue description's `1.) Design` checklist links `[Specification](<spec-gist-url>)`, `[Decisions](<decisions-gist-url>)`, or `[Request](<request-gist-url>)` secret GitHub Gists, fetch those gists (`gh gist view <gistId-or-url> --raw`) so `Implementation Decisions`, `Testing Decisions`, settled `/grill` decisions, and original request context are included in the audit.
2. **Verify Reality First:** Audit existing schemas, backend OpenAPI/routes, and client caches/APIs across affected repositories before proposing contracts or tasks; never invent unverified endpoints.
3. **Structure for Mechanical Review (`plan-rules` / `plan-review`):**
   - Extract explicit requirement IDs (`[REQ-xx]`) and map them to discrete tasks (`[TASK-xx]`) via a bi-directional traceability matrix (no self-reported percentage completeness scores).
   - Document cross-repo producer/consumer seams and safe merge/deployment ordering (schema/DB → service API → mocks/client UI).
   - Attach deterministic acceptance criteria and automated test coverage (or explicit exception note) to every task.
   - Remain in `Suggest`/`Draft` autonomy mode and record a formal `plan-rules` decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`).

## 3. GitHub Gist & Issue Publication
**Objective:** Publish each full implementation plan as a **secret GitHub Gist** and link that gist in a concise `Implementation Plan` comment on the source GitHub issue (never posting the full plan body directly in the issue comment).

### Execution Procedure:
1. **Inspect Existing Plan Comments & Gist Links:** Check the target GitHub issue's comments for an existing comment whose first Markdown heading begins with `Implementation Plan` (for example, `# Implementation Plan: <Issue Title>`) and check whether it already links a GitHub Gist (`https://gist.github.com/...`).
2. **Publish or Update the Secret GitHub Gist (Never Public):**
   - **If an editable plan gist is already linked:** Update that existing secret gist in place with the full regenerated plan Markdown (`gh gist edit <gistId> --filename issue-<number>-plan.md <planFile>` or `gh api -X PATCH gists/<gistId>`) so the URL remains stable and duplicate gists are avoided. (If the linked gist is not editable—for example, owned by another user—create a new secret gist instead.)
   - **If no plan gist exists yet (or the prior gist is not editable):** Create a new **secret** GitHub Gist containing the full plan Markdown (`gh gist create <planFile> -f issue-<number>-plan.md -d "Implementation Plan: <owner>/<repo>#<number> — <Issue Title>"`, which creates a secret gist by default—**never** pass `--public`; or `POST /gists` with `"public": false`).
   - Record the resulting gist URL (`https://gist.github.com/<owner>/<gistId>`).
3. **Post or Update a Concise `Implementation Plan` Issue Comment:**
   - **Never** embed the full implementation plan body inside the GitHub issue comment.
   - Author a concise summary comment whose title / first Markdown heading begins with `Implementation Plan` (for example, `# Implementation Plan: <Issue Title>`), including:
     - Direct link to the secret GitHub Gist (`**Plan Gist:** [issue-<number>-plan.md](<gistUrl>)`)
     - `spec-rules` / `plan-rules` decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`)
     - Target repositories and blocking dependencies (if any)
     - Summary of open `[GAP-*]` / `Blocker #*` items (if `Incomplete` / `Not Ready`, or proposed defaults if applicable)
     - Synced **Bolt Enterprise** store path (`docs/issue-<number>-plan.md`)
   - If an editable `Implementation Plan` comment already exists on the issue, update it in place (`gh api -X PATCH repos/<owner>/<repo>/issues/comments/<commentId> -F body=@<commentFile>`) to link the current gist and verdict; otherwise post a new comment (`gh issue comment <number> --repo <owner>/<repo> --body-file <commentFile>` or GitHub MCP).
4. **Update the `1.) Design` Checklist in the Issue Description:**
   - Update the GitHub issue body (`gh issue edit <number> --repo <owner>/<repo> --body-file <file>` or GitHub MCP `issue_write`) so its `1.) Design` checklist marks `Implementation Plan` complete and links the secret gist: replace `- [ ] Implementation Plan` (or any existing `Implementation Plan` line) with `- [x] [Implementation Plan](<plan-gist-url>)`, preserving the rest of the issue description and any existing `Request` / `Specification` / `Decisions` links intact.
   - If the issue description does not yet have a `1.) Design` section (e.g., `/to-spec` has not run yet), prepend:
     ```markdown
     1.) Design
     - [x] [Implementation Plan](<plan-gist-url>)
     ```
     above the existing issue body without altering or overwriting the original description text.

## 4. Bolt Enterprise Cursor Project Delivery
**Objective:** Ensure every resulting plan lands in the **Bolt Enterprise** Cursor project for review and execution tracking, in strict parity with its GitHub Gist.

### Execution Procedure:
1. Save each plan in the **Bolt Enterprise** project store under `docs/issue-<number>-plan.md` (or update the existing linked `docs/` file if already tracked), keeping its contents **identical** to the published secret GitHub Gist (and updating the gist and issue comment summary whenever `docs/issue-<number>-plan.md` is updated so there are never two diverging plans).
2. Create (or update, without duplicating) the corresponding **For Review** task in the **Bolt Enterprise** project tracker, linking the `docs/` plan file and recording the `plan-rules` / `plan-review` verdict and secret gist URL in `internal_notes` (e.g., via the `/sync` workflow).

## 5. Readiness Labeling & Project Tagging
**Objective:** Sync the combined spec and plan analysis verdict to GitHub issue labels and **Bolt Enterprise** project task tags.

### Execution Procedure:
1. **`Ready` Verdict:** When both the `spec-rules`/`spec-review` and `plan-rules`/`plan-review` checks result in `Ready`, apply the `Ready` label to the GitHub issue (removing `Incomplete` if present) and apply the `ready` tag to the task in the **Bolt Enterprise** Cursor project.
2. **`Incomplete` / `FAIL` Verdict:** When the analysis results in `Incomplete` (or `FAIL`), apply the `Incomplete` label to the GitHub issue (removing `Ready` if present) and apply the `incomplete` tag to the task in the **Bolt Enterprise** Cursor project.
