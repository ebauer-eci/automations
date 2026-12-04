# SDLC Alignment Roadmap

A plain-language gap analysis and implementation roadmap aligning **`ebauer-eci/automations`** with ECI's **SDLC Gates 1, 2, and 3** (`https://lore.eciplatform.net/tomes/engineering/guides/sdlc.md` — **Design → Build**, **Build → Testing**, and **Testing → Review**).

---

## 1. Where We Stand Today

**Overall Verdict: Partially Honored**

`builder-automations` already enforces strong planning traceability and shift-left pre-PR code review, while leaving clear gaps around explicit human gate approvals, Phase 1 context/standards checks, Phase 2 architecture/telemetry checks, and Phase 3 automated test & CI verification.

```text
  Phase 1: Design ──▶ [Gate 1] ──▶ Phase 2: Build ──▶ [Gate 2] ──▶ Phase 3: Testing ──▶ [Gate 3]
  Strong traceability              Good shift-left                 Biggest gap:
  & gap isolation;                 reviews & Draft PRs;            local `yarn test` only,
  missing human sign-off           missing ADR/OpenAPI/            no coverage, CI status,
  & customer/standards checks      telemetry/PR checklist          or PR test-report gate
```

### What Is Already Working Well
- **Traceable Design & Scope Control (`/scope`, `/plan`, `/sync`, `spec-rules`, `plan-rules`):** Extracts numbered `[REQ-xx]` requirements, rejects `TODO`/`TBD`/`WIP` placeholders, isolates `[GAP-*]` blockers (`Incomplete`) so `/build` stops before guessing, enforces bi-directional `[REQ-xx]` ↔ `[TASK-xx]` traceability, and sequences cross-repo work (`sqlgen` → backend → frontend/mobile).
- **Shift-Left Build Hygiene (`/build`):** Enforces `feature/` branches (never committing directly to `dev`/`main`), opens **Draft PRs**, and runs **`bugbot`**, **`security-review`**, and **`business-rule-review`** before pushing a PR.

### Key Shortfalls to Close
1. **No explicit human sign-off check before `/build`:** `/plan` can label an issue `Ready` on its own, and `/build` starts coding without verifying a recorded human approval.
2. **Incomplete Phase 1 spec framing:** Specs are not yet checked for **customer context & affected workflows**, **prior-art search across Tomes & Jira**, **applicable ECI standards**, or **Given/When/Then acceptance criteria per `[REQ-xx]`**.
3. **Missing Phase 2 PR & architecture outputs:** `/build` does not verify **committed ADRs**, **OpenAPI versioning/updates**, **telemetry instrumentation**, **AWS Secrets Manager / pipeline-YAML secrets rules**, **full build/compile checks**, or **structured PR descriptions linking `[REQ-xx]` and test instructions**.
4. **Thin Phase 3 verification (`/test`):** `/test` only runs local `yarn test` and skips repos using `yarn unit-test` or `yarn integration-test`. There is no Phase 3 gate checking **code coverage**, **CI/Buildkite status**, **OpenAPI/CloudEvents contracts**, **performance benchmarks**, **AI evals**, or a **per-requirement test report attached to the PR**.
5. **Informal rework, escalation & Lore integration:** `rules/*.mdc` use `alwaysApply: false`, escalation and rework bounces happen in chat rather than being recorded on the issue/PR, and plans are not bridged to **Lore Specs**.

---

## 2. Gate-by-Gate Breakdown

### Cross-Phase Foundations (Governing Phases 1–3)

| SDLC Requirement | Status | Current Behavior & Gap |
| :--- | :--- | :--- |
| **Gates are human-judgment points with recorded status** | **Partially Honored** | `plan-rules` enforces `Suggest`/`Draft` mode and records `Ready`/`Incomplete`/`Not Ready`/`Stale`, but `/build` does not verify human sign-off before coding, and Gates 2–3 leave no durable approval/status record on the PR. |
| **Lore Specs as canonical Phase 1–2 vehicle** | **Missing (Divergent)** | Workflows track specs via GitHub Issues + `# Implementation Plan` comments + Bolt Enterprise `docs/issue-<N>-plan.md` without creating or syncing a **Lore Spec** (`draft` → `review` → `completed`). |
| **Visible rework loops (bounce reason recorded)** | **Partially Honored** | `spec-rules` marks modified specs `Stale` and `plan-rules` requires full re-review on rejection, but `/build` and `/test` do not log bounce reasons on the issue/PR or flip `Ready` back to `Stale`/`Incomplete` when defects reopen requirements. |
| **Agent least privilege by phase** | **Partially Honored** | `/scope` and `/plan` never edit code; `/build` opens Draft PRs without merging; `/test` is read-only. However, `rules/*.mdc` default to `alwaysApply: false`, and `/test` cannot author missing Phase 3 tests. |
| **Structured escalation records** | **Partially Honored** | `/build` halts on `Incomplete`/`Not Ready`/`Stale`, but critical security findings, contract ambiguities, or undiagnosable failures do not write a structured escalation record onto the GitHub issue or PR. |
| **Cross-phase invariants** *(AWS Secrets Manager, no prod data destruction, non-bypassable security gates, ownership boundaries)* | **Partially Honored** | `/build` runs `security-review` and isolates changes to `feature/` branches, but lacks explicit guardrails for AWS Secrets Manager, non-bypassable CI security gates, prod-data protection, and cross-component ownership sign-off. |

---

### Gate 1: Design → Build (Phase 1)

| SDLC Gate 1 Check | Status | Current Behavior & Gap |
| :--- | :--- | :--- |
| **Numbered, independently testable functional requirements** | **Honored** | `/scope`, `/plan`, and `plan-review` extract `[REQ-xx]` IDs; `spec-rules` enforces bounded, testable intent. |
| **Measurable acceptance criteria per requirement** *(Given/When/Then preferred)* | **Partially Honored** | `plan-rules` and `plan-review` require deterministic criteria per **`[TASK-xx]`**, not per **`[REQ-xx]`** at spec review time. |
| **Customer context & affected workflows documented** | **Missing** | `spec-rules` asks for "concrete business intent," but does not require a problem-first summary, customer persona/job-to-be-done, or affected end-to-end workflows. |
| **Assumptions, dependencies, and constraints documented** | **Honored** | `spec-rules` Handover Prerequisites require functional boundaries, NFRs, constraints, external dependencies, assumptions, and residual risks. |
| **Zero unresolved blocking questions** *(open-questions log)* | **Honored** | `spec-review` flags `TODO`/`TBD`/`TBC`/`WIP`/`?` and vague adjectives; `/scope` and `/plan` track `[GAP-*]` / `Blocker #*` items and label `Incomplete`. |
| **Prior-art search completed** *(Tomes, Jira, repos)* | **Partially Honored** | `/scope` and `/plan` thoroughly audit target **repos**, but do not check **Tomes** (`tomes_search`), **Jira**, or existing repo ADRs. |
| **Relevant ECI standards & commandments identified** | **Missing** | Specs and plans do not cite applicable ECI Tomes standards (`commandments.md`, `api-design.md`, `databases.md`, `security.md`, `telemetry.md`, `auth-identity.md`). |
| **Human approval recorded on the spec** | **Missing** | `/plan` applies `Ready` automatically when checks pass; no recorded human sign-off is required before `/build` runs. |

---

### Gate 2: Build → Testing (Phase 2)

| SDLC Gate 2 Check | Status | Current Behavior & Gap |
| :--- | :--- | :--- |
| **Architecture approved by a human architect** | **Missing** | `/build` checks `Ready` state only—not recorded human architect approval of architectural choices or ADRs. |
| **API contracts defined, versioned & OpenAPI published** | **Partially Honored** | `plan-review` checks cross-repo schemas, but `/build` does not verify API versioning, updated OpenAPI specs, or regenerated client/SDK artifacts. |
| **Data-model changes documented, including migrations** | **Partially Honored** | `plan-rules` sequences migrations before service APIs, but `/build` has no check verifying migration docs/scripts when DB changes occur. |
| **ADRs written and committed; no unresolved design conflicts** | **Partially Honored** | `spec-review`/`scope` flag missing ADRs prior to `Ready`, but `/build` does not verify that required ADR files are committed to the repo. |
| **Implementation plan reviewed for correctness & coverage** | **Honored** | `plan-rules`, `plan-review`, and `/sync` verify `[REQ-xx]` ↔ `[TASK-xx]` traceability, seams, and task acceptance criteria. |
| **Clean build & lint/static checks** | **Partially Honored** | `/build` runs repo lint and targeted checks, but does not enforce a full build/compile check across every touched repo. |
| **Unit tests written and passing** | **Honored** | `plan-review` requires automated test coverage per task; `/build` runs unit tests and fixes failures before review. |
| **Complete PR description linking to spec** *(scope, test instructions, `[REQ-xx]` links)* | **Partially Honored** | `/build` opens Draft PRs linking the issue (`Part of ...` / `Fixes ...`), without enforcing scope summary, test instructions, or explicit `[REQ-xx]` links in the PR body. |
| **No critical/high static-analysis security findings** | **Partially Honored** | `/build` runs the `security-review` AI subagent, which does not substitute for deterministic SAST/dependency scanning or CI security check verification. |
| **Implementation traceable to numbered requirements** | **Partially Honored** | Traceability lives in the plan, not verified/reported as a completion checklist in the final PR body. |
| **No secrets in source, pipeline YAML, or build artifacts** | **Partially Honored** | `security-review` inspects diffs, but rules do not explicitly cover pipeline YAML, build artifacts, plan/PR text, or AWS Secrets Manager. |
| **Telemetry instrumentation present** *(logs, metrics, traces)* | **Missing** | `spec-review` checks telemetry at spec stage, but `/build` has no verification for structured logs, metrics, or OTel tracing on new surfaces. |

---

### Gate 3: Testing → Review (Phase 3)

| SDLC Gate 3 Check | Status | Current Behavior & Gap |
| :--- | :--- | :--- |
| **Every spec acceptance criterion covered by a test** | **Partially Honored** | `plan-review` verifies planned task-to-test mapping, but neither `/build` nor `/test` confirms post-build that every `[REQ-xx]` criterion has a passing test. |
| **Code coverage meets threshold** *(line/branch/function report)* | **Missing** | Neither `/build` nor `/test` captures coverage metrics or enforces a minimum threshold. |
| **No failing tests in CI / Buildkite** *(unit, integration, e2e)* | **Missing** | `/test` only runs local `yarn test` (skipping `yarn unit-test`, `yarn test:unit`, `yarn integration-test`, and e2e suites) and never inspects GitHub Actions / Buildkite CI status. |
| **Performance benchmarks within defined thresholds** | **Missing** | No skill or rule verifies or records performance benchmarks against Phase 1 NFRs. |
| **Test-execution report attached to PR** *(pass/fail per `[REQ-xx]`)* | **Missing** | `/test` and `/build` output summaries in chat only; no pass/fail report per requirement is posted to the PR. |
| **Security controls verified** *(WAFv2, TLS, KMS, Secrets Manager)* | **Missing** | No Phase 3 check confirms infrastructure/feature security controls on new external or data-handling surfaces. |
| **API contracts match OpenAPI; CloudEvents 1.0 & idempotent consumers** | **Missing** | No post-implementation check validates OpenAPI parity or CloudEvents 1.0 / consumer idempotency. |
| **Plan requirement-coverage gaps addressed** | **Partially Honored** | Checked during planning (`plan-review`), not re-verified against the implemented PR before Review. |
| **AI eval suite passes baseline thresholds** *(for AI features)* | **Missing** | No check verifies an eval harness or baseline score for AI-generated or AI-scored features. |
| **Documented failures with root-cause analysis** | **Missing** | `/test` lists failing test names in chat without requiring root-cause analysis or logging a rework bounce back to Build. |

---

## 3. Implementation Roadmap

Each milestone targets specific files in `ebauer-eci/automations` (keeping `skills/`, `.cursor/skills/`, `rules/`, `.cursor/rules/`, and `engineering/` in sync).

### Milestone 1: Human Sign-Off Gating & Cross-Phase Invariants
**Goal:** Ensure AI planning never self-authorizes code execution and blocked or bounced work leaves a clear, durable trail.

- **Distinguish AI Readiness from Human Approval:**
  - Update `rules/plan-rules.mdc` (and `engineering/1-design/plan-rules.md`) to separate **`Ready for Human Review`** (automated checks passed) from **`Approved for Build`** (human approval recorded).
  - Update `skills/plan/SKILL.md` and `skills/sync/SKILL.md` (plus `engineering/1-design/{plan,sync}.md`) to include a **Gate 1 Approval** status block in every plan.
  - Update `skills/build/SKILL.md` (`engineering/2-build/build.md`) Pre-Flight so `/build` **stops** unless recorded human approval is present (an explicit approval comment on the issue/plan or direct user confirmation when invoking `/build`), plus **architect approval** when ADRs or architecture changes are involved.
- **Codify Cross-Phase Invariants, Escalation & Rework:**
  - Add `rules/sdlc-invariants.mdc` (mirrored in `.cursor/rules/` and `engineering/`) covering:
    - **Structured Escalation Record:** Post `Phase`, `Blocker`, `Context`, `Options`, and `Recommended Next Step` onto the GitHub issue or PR before stopping on critical/high security findings, contract-breaking ambiguity, or unresolvable failures.
    - **Visible Rework Loops:** Record bounce reasons on the issue/PR and flip `Ready` back to `Stale` or `Incomplete` whenever Build/Testing uncovers a requirement or contract defect.
    - **Mandatory Safety Guardrails:** AWS Secrets Manager for all credentials, no secrets in source/YAML/plans/PRs, no prod-data destruction, no disabled security gates, and owning-team approval for cross-component schema/contract changes.
  - Evaluate setting `alwaysApply: true` (or explicit repo-scoped globs) on governance `.mdc` rules so they are always active.

### Milestone 2: Gate 1 (Design → Build) Spec Completeness & ECI Alignment
**Goal:** Ensure every issue entering `/build` has full customer context, prior-art verification, standards alignment, and requirement-level acceptance criteria.

- **Update `rules/spec-rules.mdc` & `skills/spec-review/SKILL.md`** (`engineering/1-design/{spec-rules,spec-skills}.md`):
  - Require a one-sentence problem statement, customer persona/job-to-be-done, and affected end-to-end workflows.
  - Require **prior-art search** across **Tomes** (`tomes_search` when Lore MCP is connected), **Jira**, and existing repo ADRs alongside codebase audits.
  - Require an **Applicable ECI Standards** checklist citing relevant Tomes standards (API design, databases, security, telemetry, auth, messaging).
  - Require measurable **Given/When/Then acceptance criteria per `[REQ-xx]`** at the spec stage (before task breakdown).
- **Update `skills/scope/SKILL.md` & `skills/plan/SKILL.md`:** Include the new Customer Context, Prior Art, ECI Standards, and `[REQ-xx]` Acceptance Criteria sections in generated `# Implementation Plan` comments.
- *(Optional)* Add a **Lore Spec Bridge** in `/plan` and `/sync` so teams using `https://lore.eciplatform.net` can link and track a canonical Lore Spec URL alongside the GitHub issue.

### Milestone 3: Gate 2 (Build → Testing) Engineering & PR Readiness Checks
**Goal:** Verify every Draft PR produced by `/build` carries the engineering artifacts, observability, build health, and requirement traceability required by Gate 2.

- **Update `skills/build/SKILL.md`** (`engineering/2-build/build.md`) to add a mandatory **Gate 2 Pre-PR Checklist**:
  - **ADRs & Migrations:** Verify required ADR files and data-model migration docs/scripts are committed in the repo when architectural or schema changes are in scope.
  - **API Contracts & Clients:** Verify API versioning, OpenAPI spec updates (e.g., `openapi.json`), and regenerated client/SDK types whenever endpoints or DTOs change.
  - **Telemetry & Secrets:** Verify structured logging, metrics, and OTel tracing (`eci-otel-collector` / `eci-rum`) on new surfaces, and confirm zero secrets in code, pipeline YAML, or PR descriptions.
  - **Full Build / Compile Check:** Run the repository's build/typecheck command (not only lint) across every touched repo before review gates.
  - **Structured Draft PR Template:** Enforce PR bodies containing (1) scope summary, (2) links to the tracking issue and `[REQ-xx]` coverage checklist, (3) reproducible test instructions, and (4) Gate 2 check summary.

### Milestone 4: Gate 3 (Testing → Review) Verification & PR Reporting
**Goal:** Close the Phase 3 gap so every change is verified across real unit/integration/e2e suites, CI pipelines, contracts, and requirement coverage before entering Review.

- **Extend `/test` (and/or add `/verify`)** (`skills/test/SKILL.md`, `engineering/2-build/test.md`):
  - Preserve `/test <N>` and `/test <N> --full` for strict `yarn test` execution, and add a Gate 3 verification mode (e.g., `/test <N> --gate` or a companion `/verify <N>` skill) that:
    1. **Runs Repo-Native Test Suites:** Executes the actual unit, integration, and e2e scripts defined per repo (`yarn unit-test`, `yarn test:unit`, `yarn integration-test`, Playwright/Maestro) rather than skipping repos without a root `test` script.
    2. **Checks Coverage & CI/Buildkite Status:** Captures line/branch/function coverage when available and inspects GitHub Actions / Buildkite pipeline status on the issue's PR(s), blocking Gate 3 if CI checks are failing or incomplete.
    3. **Validates Contracts, Security & AI Evals (When Applicable):** Checks OpenAPI contract parity, CloudEvents 1.0 + consumer idempotency, feature-level security controls (WAFv2/TLS/Secrets Manager), NFR benchmark notes, and AI eval suite pass thresholds for AI-powered features.
    4. **Posts a Phase 3 Test Report to the PR:** Attaches a durable comment on the PR mapping every `[REQ-xx]` acceptance criterion to its passing test(s), plus root-cause analysis and a rework bounce notice if any check fails.

### Milestone 5: Guide & Documentation Updates
**Goal:** Keep team onboarding and review guides aligned as Milestones 1–4 roll out.

- Update `README.md`, `WORKFLOW-GUIDE.md`, and `PLAN-REVIEW-GUIDE.md` after each milestone lands so the documented commands, labels (`Ready for Human Review` vs `Approved`), and Gate 1–3 checklists match the live skills and rules.
