---
name: spec
description: Sharpen a GitHub issue ("/spec 6595" or "/spec owner/repo#number") or plain-text feature idea ("/spec Add offline barcode scanning") via /grill-with-docs (grilling + domain-modeling), updating GLOSSARY.md and docs/adr/ inline, recording every /grill question and settled answer in a companion decisions file, and aligning requirements with spec-rules. Use when asked to spec, refine, or grill an issue or idea before /scope or /plan.
model: gemini-4-hydrogen-medium
---

# Spec
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable); pass `model: "gemini-4-hydrogen-medium"` when launching fact-lookup subagents.

## 1. Trigger, Input Mode & Context Intake
**Objective:** Accept either a GitHub issue reference or a plain-text prompt and assemble the initial specification context before starting `/grill-with-docs`.

### Execution Procedure:
1. **Trigger & Input Resolution:**
   - **GitHub Issue Mode:** `/spec <issueNumber>`, `/spec #<issueNumber>`, `spec <issueNumber>`, or `/spec <owner>/<repo>#<issueNumber>` (for example, `/spec 6595` or `/spec sierradata/com.sierradata.backend#123`). Default repository when only an issue number is provided: `sierradata/com.sierradata.frontend`.
   - **Plain-Text Mode:** `/spec <feature or problem description>` (for example, `/spec Add offline barcode scanning`).
   - If invoked with no arguments, ask the user for either a GitHub issue reference or a plain-text description before starting the design tree.
2. **Fetch Issue Context (GitHub Issue Mode):**
   - Fetch the issue **title**, **body**, **all comments**, `labels`, `assignees`, and any linked sub-issues or PRs via GitHub MCP (`get_issue`, `list_issue_comments`) or `gh issue view <number> --repo <owner>/<repo> --json title,body,comments,labels,assignees,url`. If the issue description's `1.) Design` checklist already links a `Request`, `Specification`, or `Decisions` secret gist, fetch those gists (`gh gist view <gistId-or-url> --raw`) as well so prior context and settled decisions are preserved.
   - Extract the problem statement, existing scope notes, linked PRs/issues, and open questions from the issue, linked gists, and comments as the starting brief.
3. **Capture Plain-Text Brief (Plain-Text Mode):**
   - Treat the user's plain-text description as the starting problem brief and identify which workspace repositories are likely involved.

## 2. Codebase & Domain-Doc Lookup (Facts First)
**Objective:** Gather verifiable facts from affected repositories and existing domain documentation before asking the user any questions.

### Execution Procedure:
1. **Lookup Facts Yourself (`grilling` Discipline):** Never ask the user for facts that exist in the codebase, schemas, or existing docs. Inspect relevant workspace repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`, ignoring `nodeskeleton`)—or the active repository—via sub-agents (passing `model: "gemini-4-hydrogen-medium"` when available) or file-search/read tools before framing Round 1.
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
   - Ask only the current **frontier** of unsettled decisions in each round using `grilling`'s interactive `AskQuestion` form (stable `Qn`, recommended option first, custom answers allowed), then **wait for the user's answers** before advancing.
   - **Decision Capture:** Track every `/grill` (`/grill-with-docs`) question encountered (`❓ Qn`) and its settled answer across rounds so they can be written into the companion decisions file (`issue-<number>-decisions.md` / `<slug>-decisions.md`) once `/grill-with-docs` completes.
   - **Guardrail:** Do not write a spec file or emit `[GAP-*]` placeholders before completing `/grill-with-docs`. Without direct user chat, stop at Round 1 and send the coordinator the form-ready frontier per `grilling`. Repeat at each unanswered decision or confirmation; wait for the user's actual answers.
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

## 4. Session Completion, `to-spec` Synthesis & Handoff
**Objective:** Once shared understanding is confirmed, synthesize the settled specification via `to-spec` (updating the target GitHub issue or outputting in chat) without premature code edits or unrequested implementation plans.

### Execution Procedure:
1. **Confirm Readiness for Spec Generation:** Once the design-tree frontier is empty, use a separate `AskQuestion` confirmation (proceed or revisit) and wait for the user to explicitly confirm shared understanding and readiness to generate the spec.
2. **Invoke `to-spec` as the Final Step:** Read and follow `../to-spec/SKILL.md`, passing along the full session context (every `/grill` question encountered and its settled answer, `GLOSSARY.md` vocabulary, created/consulted `docs/adr/` files, and `spec-rules` alignment) plus the target GitHub issue reference (`<owner>/<repo>#<number>`) if one was supplied:
   - Propose and confirm the testing **seam(s)** with the user per `to-spec` Step 2 before emitting the full spec and decisions file.
   - **Companion Decisions File:** Forming a spec always creates a companion **decisions** file matching the repo's naming convention alongside the spec file (`issue-<number>-decisions.md` alongside `issue-<number>-spec.md` for GitHub issues, or `<slug>-decisions.md` alongside `<slug>-spec.md` when writing local files in plain-text mode; e.g., `docs/issue-<number>-decisions.md` alongside `docs/issue-<number>-spec.md` in `docs/`) that records every `/grill` (`/grill-with-docs`) question encountered and its settled answer in forming the spec.
   - **If a GitHub issue was supplied** (e.g., `/spec 6595` or `/spec owner/repo#number`): per `to-spec`, archive the original issue description into a secret GitHub Gist (`issue-<number>-request.md`, preserving any existing `Request` gist link in `1.) Design` on re-run), publish the full generated spec (`issue-<number>-spec.md`) and the decisions file (`issue-<number>-decisions.md`) to **secret** GitHub Gists (`public: false` — never `--public`), and replace the GitHub issue body with the `1.) Design` checklist (`Request` checked/linked and `[Specification](<spec-gist-url>) / [Decisions](<decisions-gist-url>)` checked/linked, preserving any existing `Implementation Plan` status/link) plus all spec sections except `Implementation Decisions` and `Testing Decisions` (do **not** apply `Ready` or `ready-for-agent` labels).
   - **If plain text was supplied** (e.g., `/spec Add offline barcode scanning`): output the full generated spec and the decisions record in chat (or write `<slug>-spec.md` and `<slug>-decisions.md` alongside each other when saving local files) without creating a GitHub issue or gists unless asked.
3. **Scope Guardrail & Next Step:** Never edit application source code or fabricate an `Implementation Plan` during `/spec`; only `GLOSSARY.md`, `docs/adr/`, (when saving locally) the spec and companion decisions files, and (when an issue was supplied) the target GitHub issue body plus the `Request`, `Specification`, and `Decisions` secret gists are updated. Recommend `/spec-review`, `/spec-revision` (for post-spec corrections), `/scope <issueNumber>`, or `/plan <issueNumber>` as the next step.
