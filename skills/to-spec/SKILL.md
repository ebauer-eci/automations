---
name: to-spec
description: "Turn the current conversation (or settled /spec session) into a spec and write it to the target GitHub issue or output it in chat: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do **NOT** interview the user; just synthesize what you already know.

**Fidelity Guardrail:** Do NOT invent unstated decisions just to fill a template section. Preserve exact invariants, ordering guarantees, negative requirements, error behaviors, and numeric defaults verbatim. If any decision remains genuinely unresolved, list it explicitly under `## Open Questions / Gaps` rather than guessing.

## Process

1. **Ground in Repo & Domain Language:**
   - Explore the target repository/repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`, ignoring `nodeskeleton`) if you haven't already.
   - Check for `GLOSSARY.md` (or `GLOSSARY-MAP.md`) and `docs/adr/` in the target repo(s) if present (silently skip if absent). Use the project's canonical domain glossary vocabulary consistently (never synonyms), respect any ADRs in the touched area, and explicitly cite any consulted ADRs or surfaced conflicts rather than silently overriding them.
   - Align requirements and constraints with `spec-rules` (`rules/spec-rules.mdc`: zero `TODO`/`TBD`/`WIP` placeholders, explicit scope boundaries, NFRs, constraints, dependencies, and assumptions).

2. **Sketch & Confirm Test Seams (Mandatory Checkpoint):**
   - Before writing any spec prose, propose the **seams** where the feature will be tested:
     - A **seam** is the public observable boundary or interface where behavior can be verified without reaching into internals (for example, an API endpoint, a use-case/application boundary, or a rendered screen/component).
     - Prefer **existing seams** over new ones, pick the **highest practical seam** that covers the behavior, and aim for as few seams across the codebase as possible (**the ideal number is one**).
     - For each proposed seam, include a one-line note on **what it catches** and **what it misses**.
   - **Pause and check with the user that these seams match their expectations** before writing the full spec.

3. **Write & Deliver the Spec:**
   - Synthesize the spec using `<spec-template>` below (preserving all settled decisions without adding unconfirmed requirements).
   - **Delivery Mode:**
     - **If a GitHub issue reference was supplied** (for example, via `/spec 6595` defaulting to `sierradata/com.sierradata.frontend`, or `/spec owner/repo#number` / `/to-spec owner/repo#number`): update that GitHub issue's body with the generated spec via GitHub MCP (`issue_write`) or `gh issue edit <number> --repo <owner>/<repo> --body-file <file>`. Do **not** apply `Ready`, `ready-for-agent`, or any execution label. Report the updated GitHub issue URL in chat.
     - **If no GitHub issue reference was supplied** (for example, plain-text `/spec Add offline barcode scanning` or standalone `/to-spec`): output the full generated spec directly in chat. Do **not** create a new GitHub issue or apply triage labels unless the user explicitly asks you to publish one.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature. *(For purely internal refactors, migrations, or architectural changes where user stories are contrived, express numbered behavioral requirements `[REQ-01]`, `[REQ-02]`, ... with concrete Given/When/Then criteria instead.)*

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions (and links/IDs for any consulted or newly created `docs/adr/` files)
- Schema changes
- API contracts and cross-repo boundaries
- Non-functional requirements (auth/permissions, error handling, latency/rate limits, data privacy/PII, offline/sync behavior, telemetry)
- Specific interactions, constraints, dependencies, and assumptions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test:
  - Test external/public behavior through the agreed seam(s), not private methods or internal implementation details.
  - Mock only at true external system boundaries (third-party APIs, clocks/randomness, or test DB stand-ins), never internal collaborators.
  - Assert independent expected outcomes rather than internal call sequences.
- Which seam(s) and modules will be tested
- Prior art for the tests (similar existing test suites/patterns in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Open Questions / Gaps

*(Include only if genuinely unresolved decisions remain; omit if empty. Never guess to fill a section.)*

## Further Notes

Any further notes about the feature (residual risks, cross-repo dependencies, or links to `GLOSSARY.md` / `docs/adr/`).

</spec-template>
