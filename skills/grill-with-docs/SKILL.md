---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
model: gemini-4-hydrogen-medium
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable).

Load and follow **both** the `grilling` and `domain-modeling` skills before asking your first question. Do not guess their behavior or run an unstructured interview.

## Loading the Dependencies

- **In Cursor (or any environment without a `Skill` tool):** Use your file-reading tool (`Read`) to read:
  1. `../grilling/SKILL.md` (relative to this skill directory—for example, `.cursor/skills/grilling/SKILL.md` or `skills/grilling/SKILL.md`)
  2. `../domain-modeling/SKILL.md`
  3. `../domain-modeling/GLOSSARY-FORMAT.md`
  4. `../domain-modeling/ADR-FORMAT.md`
- **In harnesses with a native `Skill` tool (for example, Claude Code):** Call the `Skill` tool twice, for `"grilling"` and `"domain-modeling"`.

## Execution Discipline

Run both disciplines together throughout the session:
1. **Interview (`grilling`):** Map decisions as a design tree, look up codebase facts yourself instead of asking the user, ask only the current frontier of unsettled decisions per round using `grilling`'s interactive `AskQuestion` form and background handoff rules, and wait for the user's reply before advancing.
2. **Model & Document (`domain-modeling`):** Challenge inconsistent or vague terminology, test boundaries with concrete edge-case scenarios, update `GLOSSARY.md` inline the moment a term resolves (using `GLOSSARY-FORMAT.md`, lazily created, zero implementation details), and offer ADRs under `docs/adr/` (using `ADR-FORMAT.md`) only when all three ADR gates pass.
