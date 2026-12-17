---
name: spec-review
description: Audit software specifications for Definition of Ready compliance by scanning for placeholders and ambiguous language, verifying non-functional requirements and security boundaries, and checking architecture and contract consistency. Use when reviewing or validating a spec before planning begins.
model: gemini-4-hydrogen-medium
---

# Spec Skills
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable).

## 1: Ambiguity and Placeholder Scanning
**Objective:** Ensure the specification meets Definition of Ready standards before plan generation begins.

### Execution Procedure:
1. Scan all text across the full specification (if reviewing a GitHub issue whose `1.) Design` checklist links `[Specification](<spec-gist-url>)` or `[Decisions](<decisions-gist-url>)` secret GitHub Gists, fetch those gists via `gh gist view <gistId-or-url> --raw` so `Implementation Decisions`, `Testing Decisions`, and settled `/grill` decisions are included) for marker tokens: TODO, TBD, TBC, WIP, Placeholder, or trailing question marks.
2. Flag subjective or unquantified adjectives: e.g., "fast", "intuitive", "robust", "scalable", "user-friendly".
3. Require each qualitative statement to be replaced with a bounded metric (e.g.  "p95 latency < 200ms under 500 RPS").


## 2. Non-Functional Requirement (NFR) & Boundary Auditing
**Objective:** Ensure systemic constraints and non-functional requirements are fully defined.

### Execution Procedure:
1. Audit the specification against core architectural dimensions: authentication, authorization, error handling, rate limiting, data privacy, and telemetry.
2. Confirm external dependencies (third-party APIs, legacy services, message buses) declare explicit failure handling and timeout behaviors.
3. Verify security and data boundaries are documented (e.g., field-level encryption, PII handling).

## 3. Architecture & Contract Consistency Auditing
**Objective:** Confirm the specification aligns with organizational ADRs and interface standards.

### Execution Procedure:
1. Cross-reference the spec's target interfaces with existing API schemas and data models.
2. Identify breaking changes to existing contracts or database tables.
3. Ensure a formal ADR exists for any proposed changes to fundamental architectural patterns.
