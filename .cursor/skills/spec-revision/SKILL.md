---
name: spec-revision
description: Revise or correct an existing specification and its companion decisions file ("/spec-revision 6595 <correction>" or "/spec-revision <spec-path> <correction>"), decide whether /grill-with-docs needs to re-run (stopping with a form-ready Round 1 handoff when running as a background worker without direct user chat), update the spec and decisions files, re-verify spec-rules and spec-review, and sync any already-published to-spec secret GitHub Gists and 1.) Design issue body. Use when revising, correcting, or amending a settled spec.
model: gemini-4-hydrogen-medium
---

# Spec Revision
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable).

## 1. Revision Intake & Baseline Loading
**Objective:** Load the existing specification, its companion decisions file, and verified codebase context before deciding how the requested correction must be processed.

### Execution Procedure:
1. **Trigger & Input Resolution:**
   - **GitHub Issue Mode:** `/spec-revision <issueNumber> <correction>`, `/spec-revision #<issueNumber> <correction>`, or `/spec-revision <owner>/<repo>#<number> <correction>` (default repo when only an issue number is provided: `sierradata/com.sierradata.frontend`).
   - **Local / Chat Spec Mode:** `/spec-revision <spec-file-path> <correction>` (for example, `docs/issue-6595-spec.md` or `docs/<slug>-spec.md`).
   - If either the target spec reference or the requested correction/revision is missing, ask the user before proceeding.
2. **Fetch Existing Spec, Decisions & Domain Context:**
   - **If targeting a GitHub issue:** Fetch the issue **title**, **body**, **all comments**, `labels`, `assignees`, and URL via GitHub MCP (`get_issue`, `list_issue_comments`) or `gh issue view <number> --repo <owner>/<repo> --json title,body,comments,labels,assignees,url`. If the `1.) Design` checklist links `[Request](<request-gist-url>)`, `[Specification](<spec-gist-url>)`, `[Decisions](<decisions-gist-url>)`, or `[Implementation Plan](<plan-gist-url>)` secret GitHub Gists, fetch their contents (`gh gist view <gistId-or-url> --raw`) so full `Implementation Decisions`, `Testing Decisions`, settled `/grill` Q&A history, and downstream plan links are visible.
   - **If targeting local files:** Read the existing spec file and its companion decisions file matching the repo's naming convention (`issue-<number>-decisions.md` alongside `issue-<number>-spec.md`, or `<slug>-decisions.md` alongside `<slug>-spec.md`). If no decisions file exists yet, create one alongside the spec file when applying the revision.
3. **Verify Reality & Domain Docs First:** Inspect affected workspace repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`, ignoring `nodeskeleton`) and existing `GLOSSARY.md`, `GLOSSARY-MAP.md`, and `docs/adr/` files to ground the revision in verified facts before classifying impact.

## 2. Revision Triage: Decide Whether `/grill-with-docs` Must Re-Run
**Objective:** Determine whether the correction invalidates settled decisions or introduces new ambiguity (requiring `/grill-with-docs`), or is a strictly local, unambiguous fix.

### Execution Procedure:
1. **Evaluate Impact Against Settled Decisions & `spec-rules`:**
   - **Re-Run `/grill-with-docs` (`Path A`)** whenever the correction:
     - Adds, removes, or alters functional scope boundaries (in-scope vs. out-of-scope)
     - Changes API contracts, database schemas, cross-repo boundaries (`sqlgen` → `backend` → `frontend` / `mobile`), testing seams, NFRs, or auth/security boundaries
     - Contradicts, reverses, or invalidates one or more settled `/grill` answers in the decisions file, or ripples into downstream design-tree branches
     - Introduces new ambiguity, edge cases, unquantified subjective terms, or a trade-off that may warrant a `docs/adr/` entry
   - **Apply Directly Without Re-Grilling (`Path B`)** only when the correction is strictly local and self-contained—for example:
     - Correcting a verified codebase fact, typo, or phrasing/glossary alignment without changing behavior, contracts, or scope
     - Tightening or clarifying an already-settled decision where all downstream consequences are unambiguous and no other `/grill` decision is affected
2. **Execute `/grill-with-docs` When `Path A` Applies:**
   - Read and follow `../grill-with-docs/SKILL.md`, `../grilling/SKILL.md`, `../domain-modeling/SKILL.md`, `../domain-modeling/GLOSSARY-FORMAT.md`, and `../domain-modeling/ADR-FORMAT.md`, and align checks with `rules/spec-rules.mdc` / `../spec-review/SKILL.md`.
   - Seed the **design tree** with the existing spec, existing decisions file, verified codebase facts, and the requested correction, highlighting which prior `/grill` decisions are reopened or invalidated.
   - Ask only the current unsettled **frontier** using `grilling`'s interactive `AskQuestion` form (stable `Qn`, recommended option first, custom answers allowed), updating `GLOSSARY.md` and qualifying `docs/adr/` files inline as terms or architectural decisions settle.
   - **Guardrail:** Do not write or overwrite the spec file, decisions file, or secret gists—and do not emit `[GAP-*]` placeholders—before completing `/grill-with-docs`. Without direct user chat, stop at Round 1 and send the coordinator the form-ready frontier per `grilling`. Repeat at each unanswered decision or confirmation; wait for the user's actual answers.

## 3. Spec & Decisions Update + `spec-rules` / `spec-review` Verification
**Objective:** Apply the settled revision cleanly to both the specification and decisions file, then re-verify full Definition of Ready compliance.

### Execution Procedure:
1. **Update the Specification:**
   - Apply the settled revision consistently across all affected spec sections (`Problem Statement`, `Solution`, `User Stories` / `[REQ-xx]`, `Implementation Decisions`, `Testing Decisions`, `Out of Scope`, `Further Notes`), preserving all unrevised invariants verbatim.
   - If the revision alters observable boundaries or modules under test, re-propose and confirm updated testing **seam(s)** with the user per `../to-spec/SKILL.md` Step 2 before finalizing.
2. **Update the Companion Decisions File:**
   - Record the revised decision in the companion decisions file (`issue-<number>-decisions.md` alongside `issue-<number>-spec.md`, or `<slug>-decisions.md` alongside `<slug>-spec.md`):
     - When superseding or amending an existing `/grill` answer, preserve the original `❓ Qn` record (marked superseded or amended) and record the revised settled answer, rationale, and impacted spec sections/ADRs.
     - When `Path A` ran new `/grill` rounds, record every new `❓ Qn` encountered and its settled answer.
     - When `Path B` applied directly, append a revision entry recording the correction, affected section(s)/decision(s), and confirmation that no prior `/grill` decisions were invalidated.
3. **Re-Run `spec-rules` and `spec-review`:**
   - Read and execute `rules/spec-rules.mdc` and `../spec-review/SKILL.md` across the **full revised specification** (including `Implementation Decisions` and `Testing Decisions`):
     - Zero unresolved placeholders (`TODO`, `TBD`, `TBC`, `WIP`, `Placeholder`, trailing `?`) or unquantified subjective adjectives
     - Complete NFRs (auth/permissions, error handling, rate limiting, data privacy/PII, telemetry, external failure/timeout behavior) and architecture/ADR/contract consistency
   - Enforce `spec-rules` Section 4 (**Spec Immutability Post-Approval**): if a downstream `Implementation Plan` already exists (for example, `1.) Design` links `[Implementation Plan](<plan-gist-url>)`, `docs/issue-<number>-plan.md` exists, or the issue carries `Ready`), note explicitly that the revision shifts downstream plans to **`Stale`** and requires re-running `/plan` (or `/sync`) before `/build`.

## 4. Published Spec Sync (`to-spec` Gists & Issue Body) & Handoff
**Objective:** Keep already-published secret GitHub Gists and the target GitHub issue body synchronized without overwriting the original request or leaving stale downstream state unflagged.

### Execution Procedure:
1. **If the Spec Was Already Published via `to-spec` (GitHub Issue Mode):**
   - Follow `../to-spec/SKILL.md` delivery rules:
     - **Preserve `[Request](<request-gist-url>)` verbatim:** Never overwrite the original request gist.
     - **Update the `Specification` secret gist in place (`issue-<number>-spec.md`):** Run `gh gist edit <specGistId> --filename issue-<number>-spec.md <specFile>` (or `PATCH /gists/<specGistId>`). If no editable `Specification` gist link exists, create a new **secret** gist (`public: false` — never `--public`).
     - **Update the `Decisions` secret gist in place (`issue-<number>-decisions.md`):** Run `gh gist edit <decisionsGistId> --filename issue-<number>-decisions.md <decisionsFile>` (or `PATCH /gists/<decisionsGistId>`). If no `Decisions` gist link exists yet (or the existing one is not editable), create a new **secret** gist (`public: false` — never `--public`).
     - **Update the GitHub Issue Body:** Compose the `1.) Design` checklist with `- [x] [Request](<request-gist-url>)`, `- [x] [Specification](<spec-gist-url>) / [Decisions](<decisions-gist-url>)`, and the preserved `Implementation Plan` line, followed by all revised spec sections except `## Implementation Decisions` and `## Testing Decisions`. Update via `gh issue edit` or GitHub MCP `issue_write`, and do **not** apply `Ready` or `ready-for-agent`.
     - **Flag `Stale` Downstream Plan (When Applicable):** If an `Implementation Plan` is already linked or the issue is labeled `Ready`, post a concise comment (or note in the revision handoff) stating that the spec was revised so downstream plans are now **`Stale`** and `/plan <issueNumber>` must be re-run before `/build`.
   - Update local `docs/issue-<number>-spec.md` and `docs/issue-<number>-decisions.md` in parity if local `docs/` copies exist.
2. **If Local / Plain-Text Mode:** Write the updated spec and companion decisions files (`<slug>-spec.md` and `<slug>-decisions.md`) or output the revised spec and decisions entry in chat without creating a GitHub issue or gists unless asked.
3. **Scope Guardrail & Handoff:** Never edit application source code or fabricate an `Implementation Plan` during `/spec-revision`. Report the triage path taken (`Path A: re-grilled` or `Path B: direct`), `spec-rules` / `spec-review` status, updated files and secret gist URLs (`Request`, `Specification`, `Decisions`), GitHub issue URL (if applicable), and recommended next step (`/plan <issueNumber>` if downstream plan is `Stale`, or `/scope` / `/plan`).
