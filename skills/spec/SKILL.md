---
name: spec
description: Sharpen a GitHub issue ("/spec 6595" or "/spec owner/repo#number") or plain-text feature idea ("/spec Add offline barcode scanning") via /grill-with-docs (grilling + domain-modeling), updating GLOSSARY.md and docs/adr/ inline while aligning requirements with spec-rules. Use when asked to spec, refine, or grill an issue or idea before /scope or /plan.
---

# Spec
---

## 1. Trigger, Input Mode & Context Intake
**Objective:** Accept either a GitHub issue reference or a plain-text prompt and assemble the initial specification context before starting `/grill-with-docs`.

### Execution Procedure:
1. **Trigger & Input Resolution:**
   - **GitHub Issue Mode:** `/spec <issueNumber>`, `/spec #<issueNumber>`, `spec <issueNumber>`, or `/spec <owner>/<repo>#<issueNumber>` (for example, `/spec 6595` or `/spec sierradata/com.sierradata.backend#123`). Default repository when only an issue number is provided: `sierradata/com.sierradata.frontend`.
   - **Plain-Text Mode:** `/spec <feature or problem description>` (for example, `/spec Add offline barcode scanning`).
   - If invoked with no arguments, ask the user for either a GitHub issue reference or a plain-text description before starting the design tree.
2. **Fetch Issue Context (GitHub Issue Mode):**
   - Fetch the issue **title**, **body**, **all comments**, `labels`, `assignees`, and any linked sub-issues or PRs via GitHub MCP (`get_issue`, `list_issue_comments`) or `gh issue view <number> --repo <owner>/<repo> --json title,body,comments,labels,assignees,url`.
   - Extract the problem statement, existing scope notes, linked PRs/issues, and open questions from the issue and comments as the starting brief.
3. **Capture Plain-Text Brief (Plain-Text Mode):**
   - Treat the user's plain-text description as the starting problem brief and identify which workspace repositories are likely involved.

## 2. Codebase & Domain-Doc Lookup (Facts First)
**Objective:** Gather verifiable facts from affected repositories and existing domain documentation before asking the user any questions.

### Execution Procedure:
1. **Lookup Facts Yourself (`grilling` Discipline):** Never ask the user for facts that exist in the codebase, schemas, or existing docs. Inspect relevant workspace repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`, ignoring `nodeskeleton`)—or the active repository—via sub-agents or file-search/read tools before framing Round 1.
2. **Locate Existing Domain Docs (`domain-modeling` Convention):**
   - Check affected target repositories for existing `GLOSSARY.md`, `GLOSSARY-MAP.md`, and `docs/adr/` files so existing ubiquitous language and prior ADRs constrain the session.
   - Follow lazy creation rules: do **not** pre-create empty `GLOSSARY.md` or `docs/adr/` directories; create them only in the target repository (or context directory per `GLOSSARY-MAP.md`) when the first term resolves or the first qualifying ADR is accepted.

## 3. `/grill-with-docs` Session & `spec-rules` Alignment
**Objective:** Feed the assembled issue context or plain-text brief into `/grill-with-docs` (`grilling` + `domain-modeling`) while aligning every settled decision with `spec-rules`.

### Execution Procedure:
1. **Load Required Skills Explicitly (Cursor-Safe):** Before asking any questions, read and follow:
   - `../grill-with-docs/SKILL.md`
   - `../grilling/SKILL.md`
   - `../domain-modeling/SKILL.md`, `../domain-modeling/GLOSSARY-FORMAT.md`, and `../domain-modeling/ADR-FORMAT.md`
   - Align governance checks against `spec-rules` (`rules/spec-rules.mdc` / `../spec-review/SKILL.md`).
   *(In harnesses with a native `Skill` tool, you may also invoke `grilling` and `domain-modeling`; in Cursor, reading these files directly is mandatory.)*
2. **Run Round-by-Round Grilling (`grilling`):**
   - Seed the **design tree** with the fetched GitHub issue context (title, body, comments) or plain-text brief and your verified codebase facts.
   - Ask only the current **frontier** of unsettled decisions in each round using `grilling`'s exact `❓ **Qn** - **<title>**: ...` and `➡️ <recommended answer>` format (worded so `"yes"` accepts your recommendation), then **wait for the user's answers** before advancing.
3. **Model & Document Inline (`domain-modeling`):**
   - Challenge terms that conflict with `GLOSSARY.md`, sharpen overloaded or vague terms, and cross-reference terminology against real code.
   - Stress-test domain boundaries with concrete edge-case scenarios.
   - Update `GLOSSARY.md` **inline** the moment a term resolves (`GLOSSARY-FORMAT.md`: pure domain vocabulary, `_Avoid_` aliases, bold cross-references, zero implementation details).
   - Offer `docs/adr/NNNN-slug.md` (`ADR-FORMAT.md`) **sparingly** and only when all three ADR gates hold (hard to reverse, surprising without context, real trade-off).
4. **Cover `spec-rules` Definition of Ready Branches:** Ensure the design tree resolves:
   - Concrete business intent and explicit functional scope boundaries (in-scope vs. out-of-scope)
   - Target contracts, cross-repo boundaries (`sqlgen` → `backend` → `frontend` / `mobile`), and any qualifying ADRs
   - Non-functional requirements (auth/permissions, error handling, latency/scale, data privacy/PII, offline/sync behavior, telemetry)
   - Documented constraints, external dependencies, explicit assumptions, and residual risks
   - Zero unresolved placeholders (`TODO`, `TBD`, `TBC`, `WIP`, trailing `?`) or unquantified subjective adjectives

## 4. Session Completion & Handoff
**Objective:** Conclude only after shared understanding is confirmed and deliver a Definition-of-Ready specification summary without premature code edits or unrequested plans.

### Execution Procedure:
1. **Confirm Shared Understanding:** Continue rounds until the design-tree frontier is empty and the user confirms shared understanding.
2. **Deliver Settled Spec Summary:** Summarize:
   - **Source:** GitHub issue link (or plain-text brief)
   - **Intent, Scope & Edge Cases:** Settled requirements, boundaries, and resolved edge-case scenarios
   - **Domain Docs Updated:** `GLOSSARY.md` terms added/updated and any `docs/adr/` files written (or `None qualified`)
   - **Contracts, NFRs, Constraints & Risks:** Settled non-functional, security, and cross-repo boundaries
   - **Recommended Next Step:** Suggest running `/spec-review` (if auditing a written spec), `/scope <issueNumber>` (if the issue needs decomposition), or `/plan <issueNumber>` (or creating/updating the GitHub issue if the user asks).
3. **Scope Guardrail:** Never edit application source code or fabricate an `Implementation Plan` during `/spec`; only `GLOSSARY.md` and `docs/adr/` are written inline unless the user explicitly asks to publish or update a GitHub issue.
