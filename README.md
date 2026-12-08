# ECI Builder Automations

SDLC skills and design-governance rules for **ECI Builders**, packaged as a Cursor plugin (`builder-automations` in `ebauer-eci/automations`).

| Command | Example | Description |
| :--- | :--- | :--- |
| **`/scope`** | `/scope 6484` | Evaluate an individual GitHub issue; if overscoped, split into right-sized child sub-issues, isolate blockers, copy assignees/labels, link sub-issues, and generate child `Implementation Plan`s with `Ready`/`Incomplete` labels. |
| **`/plan`** | `/plan 6585` or `/plan` | Author and publish a rule-compliant `Implementation Plan` comment for a specific issue (or the past 7 days of open issues), sync to **Bolt Enterprise**, and apply `Ready`/`Incomplete` labels. |
| **`/sync`** | `/sync` or `/sync 6585` | Pull the latest `Implementation Plan` comments from open GitHub issues assigned to you (or refresh a specific issue), evaluate against `plan-rules` / `plan-review`, sync **For Review** tasks, and report verdicts. |
| **`/build`** | `/build 6585` | Implement a `Ready` plan on `feature/` branches across target repositories, run targeted tests/lint, pass `bugbot`, `security-review`, and `business-rule-review` gates, and open a Draft PR. |
| **`/rework`** | `/rework 6585` or `/rework 6483 6484` | Address rework/QA feedback on one or more issues, produce a per-issue summary of requested fixes and why each was missed (including out-of-scope items), implement fixes on `rework/<issue-number>` (or grouped `rework/<issue1>-<issue2>`) off `dev`, pass branch-diff-scoped pre-PR gates, and open Draft PR(s). |
| **`/review`** | `/review 1234` or `/review rework 1234` | Resolve a PR (or its associated `rework/<issueNumber>-...` branch) across `~/projects/com.sierradata/*` workspace repos, guard against dirty working trees/diverged branches, fetch, and check out the branch(es). |
| **`/test`** | `/test 6582` or `/test 6582 --full` | Run `yarn test` on test files created/modified for an issue (no full-suite fallback), or pass `--full` / `full` to run the full `yarn test` suite across touched repos. |
| **`/spec-review`** | `/spec-review` | *(Supporting)* Audit a specification for Definition of Ready compliance, placeholders, NFR/security boundaries, and architecture/contract consistency. |
| **`/plan-review`** | `/plan-review` | *(Supporting)* Audit an implementation plan for bi-directional `[REQ-xx]` ↔ `[TASK-xx]` traceability, cross-repo sequencing, and deterministic acceptance criteria. |

> **Guides:** Read the [Workflow Guide](./WORKFLOW-GUIDE.md) for the step-by-step `/scope` → `/plan` → `/sync` → `/build` flow, the [Plan Review Guide](./PLAN-REVIEW-GUIDE.md) for a plain-language walkthrough of plan sections, `[REQ-*]` / `[TASK-*]` / `[GAP-*]` tags, `Ready` vs `Incomplete`, and how to resolve blockers, and the [SDLC Alignment Roadmap](./ROADMAP.md) for how `builder-automations` maps to ECI's SDLC Gates 1–3 and upcoming milestones.

---

## Installation

### Cursor IDE (Personal / Project Scope)
1. Open **Customize** in the Cursor sidebar.
2. Select **From GitHub Repository** and enter `https://github.com/ebauer-eci/automations`.
3. Select **`builder-automations`**, click **Install**, and choose **User** (available across all repos) or **Project** scope.

### Cursor CLI
Register the marketplace repository, then install/enable **`builder-automations`** in **Customize**:

```bash
/Applications/Cursor.app/Contents/Resources/app/bin/cursor agent plugin marketplace add https://github.com/ebauer-eci/automations
```

For local ad-hoc CLI sessions without installing from GitHub:

```bash
/Applications/Cursor.app/Contents/Resources/app/bin/cursor agent --plugin-dir /path/to/automations
```

### Team / Cloud Agents (Enterprise Dashboard)
1. Go to **Cursor Dashboard → Plugins & MCPs → Team marketplaces → New marketplace**.
2. Choose **Import from repository** and enter `https://github.com/ebauer-eci/automations`.
3. Add **`builder-automations`** and set its install policy (**Default On** or **Required**). Hosted Cloud Agents receive account- and team-installed marketplace plugins automatically.

### Multi-Root Workspace (`sds.code-workspace`)
Including `automations` as a folder in a Cursor `.code-workspace` automatically loads `.cursor/skills/` and `.cursor/rules/` from the workspace.

---

## End-to-End SDLC Workflow

```text
  GitHub Issue (#N)
         │
         ▼
     /scope <N>
         ├── Right-sized ──────────────────────────┐
         └── Overscoped                            │
              ├── Shared foundation slice(s)       │
              ├── Independent vertical slices      │
              └── Isolated blocked/deferred slices │
                    │ (sub-issues linked +         │
                    │  assignees/labels copied)    │
                    ▼                              ▼
                 /plan <N>   (or weekly batch via /plan)
                    │
                    ├── /sync [<N>] (pull assigned GitHub plans & review verdicts)
                    ├── Open blockers / gaps ──▶ Label: Incomplete (stops /build)
                    └── Definition of Ready  ──▶ Label: Ready
                                                      │
                                                      ▼
                                                  /build <N>
                                                      │ (feature/ branch -> tests/lint
                                                      │  -> bugbot + security + business-rule gates)
                                                      ▼
                                                   Draft PR  ◀──▶  /test <N> [--full] (yarn test)
                                                      │
                                                      ▼ (if QA/review feedback)
                                                  /rework <N>
                                                      │ (rework/<N>-* branch -> root-cause summary
                                                      │  -> fixes + gates -> Draft PR)
                                                      ▼
                                                   Draft PR
```

---

## Core Workflow Skills

### 1. `/scope` — Evaluate & Decompose Issues

**When to use:** Starting from an unassigned/unscoped GitHub issue—especially large cross-repo specs—before committing to implementation planning.

**Examples:**
- `/scope 6484`
- `scope 6484`
- `scope sierradata/com.sierradata.frontend#6484`

*(Defaults to `sierradata/com.sierradata.frontend` when only an issue number is provided.)*

**Behavior:**
1. **Intake & Codebase Audit:** Reads the issue title, body, comments, `labels`, `assignees`, and existing sub-issues, then audits affected repositories (`sqlgen`, `com.sierradata.backend`, `com.sierradata.frontend`, `com.sierradata.mobile`, ignoring `nodeskeleton`) to verify real schemas, routes, and shared-file seams.
2. **Sizing Assessment:**
   - **Already Right-Sized:** Avoids unnecessary splitting; states why the issue is cohesive and runs the `/plan` workflow directly on that issue while preserving `assignees` and area/product labels.
   - **Overscoped:** Breaks the parent scope into:
     - **Shared Foundation / Prerequisite Slice(s)** (schema, permissions, core APIs, client plumbing)
     - **Independent Vertical Slices** (parallelizable backend + client deliverables)
     - **Isolated Blockers / Deferred Scope** (missing features, open ADRs, or ambiguous specs so they do not hold back unblocked slices)
3. **Confirmation & Child Creation:** Presents the breakdown (titles, `[REQ-xx]` coverage, target repos, dependencies, blockers) for confirmation unless immediate creation was authorized, then creates each child issue referencing `Part of <owner>/<repo>#<parentNumber>`.
4. **Metadata, Sub-Issues & Parent Summary:** Copies the parent's `assignees` and area/product labels (excluding per-issue readiness labels) to every child, links each child as a formal GitHub sub-issue, and posts a summary comment on the parent issue with the dependency map and coordination seams.
5. **Child Planning & Readiness Labeling:** Runs `/plan` on each newly created child issue, posts `# Implementation Plan: ...` on each child, applies `Ready` or `Incomplete`, and syncs plans/verdicts to the **Bolt Enterprise** Cursor project when applicable.

**Outputs:**
- Linked GitHub child sub-issues with inherited `assignees` and area/product labels
- Summary comment on the parent issue
- `Implementation Plan` comment and `Ready` / `Incomplete` label on every child issue

---

### 2. `/plan` — Author & Publish Implementation Plans

**When to use:** Creating or refreshing a rule-compliant `Implementation Plan` for a single issue or catching up on open assignments from the past week.

**Examples:**
- `/plan 6585`
- `plan sierradata/com.sierradata.frontend#6585`
- `/plan` *(weekly batch: plans open issues created or updated in the past 7 days missing an up-to-date `Implementation Plan` comment)*

*(Defaults to `sierradata/com.sierradata.frontend` when only an issue number is provided.)*

**Behavior:**
1. **Scope Resolution:** Targets the specified issue or queries open issues from the last 7 days needing an up-to-date plan.
2. **Governance & Reality Audit:** Applies `spec-rules`, `spec-review`, `plan-rules`, and `plan-review`; verifies actual schemas, backend OpenAPI/routes, and client caches/APIs across affected repos without inventing unverified endpoints.
3. **Traceable Plan Structure (`Suggest`/`Draft` mode):**
   - Extracts `[REQ-xx]` requirements and maps them to `[TASK-xx]` tasks in a bi-directional traceability matrix (no self-reported percentage completeness).
   - Documents cross-repo producer/consumer seams and merge/deployment order (`schema/DB → service API → mocks/client UI`).
   - Attaches deterministic acceptance criteria and automated test coverage (or an explicit waiver note) to every task.
   - Records a formal `plan-rules` decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`).
4. **Publication & Project Sync:** Posts the plan on the GitHub issue headed by `Implementation Plan` (e.g., `# Implementation Plan: <Issue Title>`), saves/updates `docs/issue-<number>-plan.md` in the **Bolt Enterprise** project store, and creates/updates the **For Review** task with the verdict in `internal_notes`.
5. **Readiness Labeling:**
   - Applies `Ready` on GitHub (removing `Incomplete`) + `ready` tag in **Bolt Enterprise** when both spec and plan checks pass as `Ready`.
   - Applies `Incomplete` on GitHub (removing `Ready`) + `incomplete` tag in **Bolt Enterprise** when open blockers or `FAIL` findings remain.

**Outputs:**
- GitHub comment beginning with `# Implementation Plan`
- Synced `docs/issue-<number>-plan.md` + **For Review** task in **Bolt Enterprise**
- `Ready` or `Incomplete` GitHub label and matching project tag

---

### 3. `/sync` — Pull Assigned GitHub Plans & Review Verdicts

**When to use:** Importing newly posted `Implementation Plan` comments from open GitHub issues assigned to you—or refreshing an existing plan file and review verdict for a specific issue.

**Examples:**
- `/sync` *(pulls all open issues assigned to `@me` with an `Implementation Plan` comment, skipping issues already synced/tracked)*
- `/sync 6585` *(targeted sync/refresh for a specific issue without creating duplicate tracker tasks)*
- `sync sierradata/com.sierradata.frontend#6585`

*(Defaults to `sierradata/com.sierradata.frontend` when only an issue number is provided.)*

**Behavior:**
1. **User & Issue Discovery:** Resolves the current GitHub user (`gh api user --jq .login` or GitHub MCP `get_me`) and fetches open assigned issues (in batch mode, skipping issues already tracked in `for-review`, `in-progress`, `queued`, `done`, or `canceled`).
2. **Plan Extraction & Storage:** Extracts the latest `Implementation Plan` comment from each target issue and writes/updates `docs/issue-<number>-plan.md` in the **Bolt Enterprise** project store.
3. **Governance Evaluation:** Audits each plan against `plan-rules` and `plan-review` (traceability, cross-repo seams/sequencing, acceptance criteria, test coverage) and determines its formal decision state (`Ready`, `Not Ready`, `Incomplete`, or `Stale`).
4. **Tracker Sync & Report:** Creates a **For Review** task linking the `docs/` file (or updates the existing task's `internal_notes` and `ready`/`incomplete` tag on targeted refresh) and reports all synced plans and review verdicts.

**Outputs:**
- Saved/refreshed `docs/issue-<number>-plan.md` file(s)
- Synced **For Review** task(s) with verdicts in `internal_notes` and `ready`/`incomplete` tags
- Summary report of synced plans, review verdicts, and any open blockers

---

### 4. `/build` — Implement Ready Plans & Open Draft PRs

**When to use:** Implementing a verified, `Ready` plan across target repositories once all spec and plan blockers are resolved.

**Examples:**
- `/build 6585`
- `build 6585`
- `build docs/issue-6585-plan.md`

**Behavior:**
1. **Pre-Flight Readiness Check:** Locates the synced plan (`docs/issue-<N>-plan.md` or GitHub `Implementation Plan` comment) and verifies the recorded decision state is `Ready`. If the state is `Incomplete`, `Not Ready`, or `Stale`, **stops immediately** before editing code and surfaces the open `[GAP-*]` blockers.
2. **Branch Setup:** Resolves target repositories and dependency order (e.g., `com.sierradata.backend` before `com.sierradata.frontend` / `com.sierradata.mobile`, ignoring `nodeskeleton`) and creates `feature/<short-slug>` (e.g., `feature/issue-<N>-<short-slug>`) off `dev`, the repo default branch, or an unmerged stacked parent PR branch. Never commits to `dev` or uses `cursor/`.
3. **Ordered Implementation & Repo Rules:** Executes `[TASK-01..N]` in dependency order while enforcing repository rules:
   - **`com.sierradata.backend`:** Follows `.cursor/rules/` and `.cursor/skills/v2-endpoint/SKILL.md` (domain invariants/transitions in `domain2`/`domain`, thin `Pg*Repository` with `SystemStatusMapper` & `PgAuditedWriter`, no domain fallback heuristics in `Pg*Queries` SQL, `z.strictObject` DTOs + `*ResponseMapper`s, never citing `SQL-Generator` paths).
   - **`com.sierradata.frontend` / `com.sierradata.mobile`:** Follows repo `.cursor/rules/` and keeps authoritative business rules on the backend.
4. **Targeted Verification:** Runs repo checks (e.g., `yarn check-v2-strict`, `yarn lint-v2`, `yarn unit-test` on backend; `yarn lint`, `yarn test:unit` / `yarn test` on frontend/mobile) and fixes all failures before review.
5. **Mandatory Pre-PR Review Gates:** Runs **`bugbot`**, **`security-review`**, and (when touching backend/domain/SQL or domain logic) **`business-rule-review`** against `<base>...HEAD`, resolving all findings and re-verifying checks after fixes.
6. **Commit, Push & Draft PR:** Commits and pushes `feature/<short-slug>`, opens a **Draft PR** (`draft: true`) targeting the resolved base branch (`stack_on` when stacked), links the issue (`Part of ...` or `Fixes ...`), and outputs a handoff report with PR URLs, commit SHAs, test/lint results, review-gate outcomes, and any manual follow-ups.

**Outputs:**
- `feature/<short-slug>` branch(es) pushed to `origin`
- Draft PR(s) linked to the tracking issue
- Execution handoff report (PR URLs, SHAs, test/lint results, review-gate outcomes, manual follow-ups)

---

### 5. `/rework` — Address Post-Build & QA Feedback

**When to use:** Addressing QA, tester, or reviewer rework feedback on one or more issues after an initial build or PR.

**Examples:**
- `/rework 6585`
- `/rework #6585`
- `/rework 6483 6484`
- `/rework #6483, #6484`
- `rework sierradata/com.sierradata.frontend#6585`

*(Defaults to `sierradata/com.sierradata.frontend` when only issue numbers are provided.)*

**Behavior:**
1. **Context & Rework Analysis (Per Issue):** Parses and deduplicates all specified issue numbers, loads each GitHub issue, its `Implementation Plan` comment (and/or synced `docs/issue-<N>-plan.md`), and its rework feedback comment(s). Writes a per-issue plain-English summary of **Requested Fixes** and **Why Each Was Missed** (missed requirement, edge case, wrong assumption, or explicitly **out of scope** relative to the original plan—noting out-of-scope items clearly while still implementing them).
2. **Branch Setup:** Resolves target repositories and creates `rework/<issue-number>-<short-slug>` per independent issue (or `rework/<issue1>-<issue2>` / `rework/<primary-issue>-and-more` when multiple issues share overlapping changes in a repo) off `dev` / the repo's integration branch (never committing directly to `dev` or using `cursor/`).
3. **Implementation & Verification:** Implements every requested fix in dependency order while enforcing repository architecture rules, adds/updates tests, and runs targeted tests, typechecks, and linters.
4. **Mandatory Pre-PR Review Gates:** Runs **`bugbot`**, **`security-review`**, and (when touching backend/domain/SQL or domain logic) **`business-rule-review`** strictly scoped to `origin/dev...HEAD` / `dev...HEAD`, re-verifying checks after fixes.
5. **Commit, Push & Draft PR:** Commits and pushes each `rework/...` branch, opens **Draft PR(s)** (`draft: true`) with the per-issue rework summary and fix details, and delivers a final handoff report.

**Outputs:**
- `rework/<issueNumber>-<short-slug>` branch(es) pushed to `origin`
- Draft PR(s) with requested fixes, root-cause summary, and fix details
- Execution handoff report (PR URLs, SHAs, rework summary, test/lint results, review-gate outcomes, manual follow-ups)

---

### 6. `/review` — Check Out PR Feature or Rework Branches

**When to use:** Checking out a PR's `feature/` branch (or its associated `rework/` branch) across local workspace repositories (`~/projects/com.sierradata/*`) to inspect or test changes.

**Examples:**
- `/review 1234` *(or `/review #1234`, `/review owner/repo#1234`, or a full PR URL)*
- `/review rework 1234` *(checks out the `rework/<issueNumber>-...` branch associated with PR `#1234`)*
- `review 1234` / `review rework 1234`

> **Built-in `/review` Precedence Note:** Cursor ships a built-in `~/.cursor/skills-cursor/review/SKILL.md` (`disable-model-invocation: true`) that prompts for Bugbot vs. Security Review when invoked as bare `/review`. Always include a PR number (`/review 1234` or `/review rework 1234`)—or invoke in natural language (`review 1234`)—so the workspace/plugin skill resolves the PR checkout flow cleanly.

**Behavior:**
1. **PR & Multi-Repo Resolution:** Resolves the PR across `~/projects/com.sierradata/*` (ignoring `nodeskeleton`) and any sibling multi-repo PRs linked via the PR body or tracking issue.
2. **Mode Selection:** Targets the PR's `head.ref` feature branch by default, or resolves the `rework/<issueNumber>-...` branch/PR when `rework` is specified (stopping if no `rework/` branch exists).
3. **Dirty Tree & Divergence Guard:** Checks `git status --porcelain` before switching branches—never discarding or resetting uncommitted changes—fetches `origin`, and fast-forwards (`git pull --ff-only`) if a local branch already exists.

**Outputs:**
- Checked-out PR feature or `rework/` branch(es) across target workspace repo(s)
- Summary of PR URL(s), linked issue(s), branch name(s), `HEAD` SHA(s), and any repos blocked by dirty working trees

---

### 7. `/test` — Run `yarn test` Across Issue Repositories

**When to use:** Running issue-scoped test files created or modified for a specific issue, or running the full `yarn test` suite across touched repos with `full`.

**Examples:**
- `/test 6582` *(issue-scoped test files only; no full-suite fallback)*
- `/test #6582`
- `/test 6582 --full` *(or `/test 6582 full` — full `yarn test` suite in each qualifying touched repo)*
- `test sierradata/com.sierradata.frontend#6582`

*(Defaults to `sierradata/com.sierradata.frontend` when only an issue number is provided.)*

**Behavior:**
1. **Resolve Touched Repositories:** Identifies every repository associated with the issue from its GitHub body/`Implementation Plan` (or `docs/issue-<N>-plan.md`), linked PRs/branches, or workspace repos with matching `feature/*<N>*` branches (ignoring `nodeskeleton`).
2. **Filter to `yarn test` Only:** Checks each touched repository's `package.json` for a `test` script runnable via `yarn test` (ignoring anything not initiated with `yarn test`).
3. **Select Scope (Default vs. `full`):**
   - **Default (no `full` flag):** Resolves only the test files created or modified for `#<N>` from its PRs, commits, or `feature/*<N>*` diff and runs `yarn test <file1> <file2> ...`. If no issue-specific test files exist in a qualifying repo, skips it rather than falling back to the full suite.
   - **With `--full` / `full`:** Runs the full `yarn test` suite in every qualifying touched repo.
4. **Run & Report (Read-Only):** Executes without modifying code and reports pass/fail/skipped results per repo.

**Outputs:**
- Per-repository `yarn test` pass/fail summary (with branch, command run, and any failure details)
- List of touched repositories skipped (no `yarn test` script or, in default mode, no issue-specific test files)

---

## Supporting Rules & Review Skills

| Component | Path | Purpose |
| :--- | :--- | :--- |
| **`spec-rules`** | `rules/spec-rules.mdc` | Enforces Definition of Ready, zero unresolved placeholders (`TODO`/`TBD`/`WIP`), handover prerequisites (scope, ADRs, contracts, NFRs, constraints, risks), and post-approval spec immutability (`Stale` on edit). |
| **`spec-review`** | `skills/spec-review/SKILL.md` | Audits specs for placeholders/ambiguous adjectives, NFR & security boundaries (auth, rate limiting, PII, timeouts), and architecture/contract consistency with existing schemas and ADRs. |
| **`plan-rules`** | `rules/plan-rules.mdc` | Enforces zero-trust coverage (no self-reported `%` scores), mandatory task-to-acceptance-criteria linkage, multi-repo producer/consumer & merge sequencing, full re-review on rejection, `Suggest`/`Draft` planner autonomy, and formal decision states (`Ready`, `Not Ready`, `Incomplete`, `Stale`). |
| **`plan-review`** | `skills/plan-review/SKILL.md` | Mechanically audits plans via forward/backward `[REQ-xx]` ↔ `[TASK-xx]` traceability matrices, cross-repo seam & sequencing checks, and deterministic pass/fail assertions + automated test coverage per task. |

---

## Repository Structure

```text
.
├── .cursor-plugin/
│   ├── marketplace.json      # GitHub marketplace index for Cursor import
│   └── plugin.json           # builder-automations plugin manifest
├── .cursor/                  # Workspace-level discovery (for .code-workspace use)
│   ├── rules/
│   └── skills/
├── engineering/              # Human-readable SDLC reference docs by phase
│   ├── 1-design/
│   └── 2-build/
├── rules/                    # Plugin-root governance rules (.mdc)
└── skills/                   # Plugin-root Cursor skills (SKILL.md)
```
