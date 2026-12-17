---
name: plan-review
description: Audit implementation plans using bi-directional Spec-to-Plan traceability matrices, cross-repo seam and sequencing checks, and deterministic acceptance criteria inspection. Use when reviewing, auditing, or validating an implementation plan or task breakdown before coding.
model: gemini-4-hydrogen-medium
---

# Plan Skills
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable).

## 1: Bi-Directional Traceability Analysis
**Objective:** Establish true mechanical coverage between specification requirements and proposed tasks.

### Execution Procedure:
1. Spec → Plan (Forward Trace): Map every requirement identifier ([REQ-xx]) to at least one discrete execution task ([TASK-xx]). Tag any unreferenced requirement as an uncovered gap.
2. Plan → Spec (Backward Trace): Trace every execution task back to an explicit requirement ID. Flag any task lacking a parent requirement as unapproved scope creep, unless explicitly classified under [INFRA], [CHORE], or [TEST].
3. Evidence Matrix Compilation: Construct a tabular matrix of requirement-to-task mappings; reject aggregate percentage summaries.

## 2. Cross-Repo Seam & Sequencing Analysis
**Objective:** Prevent runtime failures and integration bottlenecks across repository boundaries.

### Execution Procedure:
1. Map all tasks involving API schemas, shared types, or protobuf definitions across target repositories.
2. Verify that for every data-producing task in a service repository, an exact consuming task exists in the client repositories.
3. Validate execution order: confirm schema/database changes precede service implementations, and mock definitions precede frontend client builds.

## 3. Acceptance Criteria & Validation Hook Inspection
**Objective:** Verify that every planned task provides concrete pass/fail assertions for developers and test runners.

### Execution Procedure:
1. Inspect the linked acceptance criteria for each planned task.
2. Confirm criteria specify deterministic assertions: expected HTTP status codes, exact schema responses, state mutations, or error structures.
3. Confirm each task outlines automated test coverage (unit, integration, or end-to-end) or carries an approved exception justification.
