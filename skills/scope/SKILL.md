---
name: scope
description: Evaluate and scope an individual GitHub issue (e.g., "/scope 6484" or "scope <issueNumber>"); if overscoped, decompose it into right-sized, independent child sub-issues that isolate blockers, copy parent assignees and area/product labels, link sub-issues and post a parent summary comment, generate an Implementation Plan for each child using spec-rules, spec-review, plan-rules, plan-review, and plan, publish each plan as a secret GitHub Gist linked in an Implementation Plan issue comment, and apply Ready or Incomplete labels; if already right-sized, hand off directly to planning without unnecessary splitting. Use when asked to scope an issue, run /scope <issueNumber>, or break down an overscoped assignment.
model: gemini-4-hydrogen-medium
---

# Scope
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable).

## 1. Issue Intake, Invocation & Sizing Assessment
**Objective:** Resolve the targeted GitHub issue, capture its metadata and technical reality, and determine whether it is already right-sized or overscoped.

### Execution Procedure:
1. **Trigger & Invocation:** Activate when invoked with an individual issue reference such as `/scope <issueNumber>`, `scope <issueNumber>`, or `scope <owner/repo#issueNumber>` (for example, `/scope 6484`; default repo: `sierradata/com.sierradata.frontend` when only an issue number is provided).
2. **Read Issue Metadata & Context:**
   - Fetch the issue title, body, all comments (including any existing `Implementation Plan`, spec audit, or stakeholder clarifications), `labels`, `assignees`, and any already-linked sub-issues. If the issue body's `1.) Design` checklist links `[Specification](<spec-gist-url>)`, `[Decisions](<decisions-gist-url>)`, or `[Request](<request-gist-url>)` secret GitHub Gists, fetch those gists (`gh gist view <gistId-or-url> --raw`) so full `Implementation Decisions`, `Testing Decisions`, settled `/grill` decisions, and original request details are included.
   - Record the issue's exact `assignees` list and area/product labels (for example, `SDS - Mobile App 2.0`) so they can be preserved or propagated to child issues.
3. **Verify Reality Across Repositories:** Audit affected repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`, ignoring `nodeskeleton`) to verify existing schemas, endpoints, UI flows, and shared-file seams before deciding slice boundaries.
4. **Sizing Assessment (Right-Sized vs. Overscoped):**
   - **Already Right-Sized:** If the issue already represents a single cohesive, independently deliverable unit of work—with no distinct shared foundation to extract, no independent parallel vertical slices, and no separable blocked requirements holding back unblocked scope—**do not split** unnecessarily. State why the issue is right-sized and proceed directly via the `plan` workflow for that issue (publish/update its secret GitHub Gist and concise `Implementation Plan` comment linking that gist, sync to the **Bolt Enterprise** project if applicable, and apply `Ready` or `Incomplete`), keeping existing `assignees` and area/product labels intact.
   - **Overscoped:** If the issue bundles multiple independent vertical slices, mixes shared cross-repo plumbing with downstream feature work, or contains un-specced/blocked requirements alongside actionable scope, continue to Sections 2–4 to decompose it into child sub-issues.

## 2. Scope Decomposition & Blocker Isolation
**Objective:** Break an overscoped parent issue into right-sized, independently deliverable child issues that isolate blockers and preserve 100% requirement coverage.

### Execution Procedure:
1. **Apply Spec & Plan Governance:** Evaluate the parent issue against `spec-rules`, `spec-review`, `plan-rules`, and `plan-review` to extract discrete requirements (`[REQ-xx]`), non-functional constraints (`[NFR-xx]`), cross-repo contracts, and open ambiguities or missing prerequisites.
2. **Design Child Slices:**
   - **Shared Foundation / Prerequisite Slice(s):** Extract shared schema changes, permissions, core API contracts, or common client plumbing into a prerequisite child issue when multiple downstream slices depend on them.
   - **Independent Vertical Slices:** Group cohesive end-to-end capabilities (backend + client) into self-contained child issues that can be planned, reviewed, and implemented in parallel once prerequisites land.
   - **Isolated Blockers / Deferred Scope:** Split requirements with missing prerequisite features, unresolved ADRs, or severe spec gaps into dedicated child issues so they do not block unblocked slices from reaching `Ready`.
3. **Verify Complete Coverage & Seams:**
   - Confirm every parent requirement maps to a child issue with zero dropped scope and clear ownership boundaries.
   - Document dependency ordering and any shared-file coordination seams across sibling child issues.
4. **Confirm or Create Breakdown:**
   - Present the proposed child issue list (titles, `[REQ-xx]` coverage, target repositories, dependencies, and isolated blockers) for confirmation before writing to GitHub unless the user explicitly authorized immediate creation.
   - Once confirmed, create each child issue in the parent issue's repository with a self-contained description referencing `Part of <owner>/<repo>#<parentNumber>`, explicit requirement scope, target repositories, dependencies, and applicable open blockers.

## 3. Child Metadata, Sub-Issue Linking & Parent Summary
**Objective:** Preserve ownership and categorization on every child issue and keep the parent issue as a clean, traceable coordination hub.

### Execution Procedure:
1. **Propagate Assignees & Labels:**
   - Assign every newly created child issue to the exact same `assignees` as the parent issue.
   - Copy relevant area, product, and category labels from the parent issue onto each child issue, **excluding** per-issue readiness/workflow labels (`Ready`, `Incomplete`, `Not Ready`, `Stale`) until each child's own plan is evaluated.
2. **Link as GitHub Sub-Issues:** Link every newly created child issue as a formal GitHub sub-issue of the parent issue.
3. **Post Parent Summary Comment:** Post a summary comment on the parent issue documenting:
   - The created child sub-issues (issue links, titles, covered requirements, and target repositories).
   - The dependency/parallelism map and any shared-file coordination seams.
   - Isolated blockers/deferred slices and each child's readiness status.

## 4. Child Implementation Plans & Readiness Labeling
**Objective:** Produce an `Implementation Plan` for every newly created child issue and label each child strictly by its verified Definition of Ready state.

### Execution Procedure:
1. **Author Child Implementation Plans:** For each newly created child issue, run the `plan` skill workflow guided by `spec-rules`, `spec-review`, `plan-rules`, and `plan-review`:
   - Audit affected repositories so every task references verified schemas, routes, DTOs, and UI modules.
   - Include `[REQ-xx]` → `[TASK-xx]` bi-directional traceability, cross-repo producer/consumer seams and merge/deployment order (schema/DB → service API → client UI), deterministic acceptance criteria and automated test coverage per task, and a formal `spec-rules` + `plan-rules` decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`) in `Suggest`/`Draft` mode.
2. **Publish Child Plans via Secret Gist:** Publish each child's full plan as a **secret GitHub Gist** (never `--public`), post (or update) a concise comment on its GitHub issue—whose first Markdown heading starts with `Implementation Plan` (for example, `# Implementation Plan: <Child Title> (#<childNumber>)`)—linking the secret gist and summarizing the decision state, target repositories, and any open blockers (never pasting the full plan body inline), and update the child issue description's `1.) Design` checklist to `- [x] [Implementation Plan](<plan-gist-url>)`.
3. **Apply Readiness Labels (`Ready` vs `Incomplete`):**
   - **`Ready`:** When the child's spec and plan meet Definition of Ready and pass both `spec-rules`/`spec-review` and `plan-rules`/`plan-review` with a `Ready` decision state, apply the `Ready` label to the child issue (removing `Incomplete` if present).
   - **`Incomplete`:** When the child has open spec blockers, missing ADRs/contracts, or unresolved plan gaps (`Incomplete` / `Not Ready` / `FAIL`), apply the `Incomplete` label to the child issue (removing `Ready` if present) and list the exact blockers preventing `Ready` status.
4. **Sync Bolt Enterprise Project (When Applicable):** Save/update `docs/issue-<childNumber>-plan.md` (and `docs/issue-<parentNumber>-split-plan.md` if tracking the master split) and sync/update **For Review** tasks and readiness tags (`ready` / `incomplete`) in the **Bolt Enterprise** Cursor project without creating duplicates.
