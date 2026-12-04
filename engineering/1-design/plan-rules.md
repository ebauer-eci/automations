# Plan Rules
---

## The Zero-Trust Coverage Principle
Never accept an AI planner's self-reported completeness score or status flags (such as "100% complete"). The engine generating the plan also grades its own coverage; inspect mechanical evidence, not self-reported counts.

## Mandatory Task-to-Criteria Linkage
Every discrete execution task must link directly to observable, unambiguous acceptance criteria. Absent acceptance criteria, the gate does not open; otherwise, developers and coding agents have no validation baseline to assert against.

## Multi-Repo Dependency & Contract Alignment
Plans spanning multiple repositories (e.g., Backend, Frontend, Mobile, SQLGen) must explicitly document:

- Symmetrical producer/consumer tasks (e.g., backend endpoint delivery paired with client consumption)
- Safe merge and deployment ordering (e.g., database migration → service API → client UI)
0 Cross-repo interface and contract compatibility

## Re-Review From Scratch on Rejection
Plan regeneration does not currently ingest prior rejection comments; it generates anew from the base spec alone. Never perform an incremental or diff-based review on a regenerated plan; re-audit the entire plan from scratch.

## Standard Decision States & Explicit Debt
Every plan review must conclude with one of four formal states:

- Ready: Traceability verified, acceptance criteria present, dependencies sequenced.
- Not Ready: Gaps identified, missing tests, unmapped tasks. Advances to code are blocked.
- Incomplete: Handover artifacts, contracts, or acceptance conditions missing.
- Stale: Upstream spec, dependencies, or architectural contracts changed post-approval.

Exceptions Policy: If an exception is authorized (e.g., bypassing a test requirement to unblock prototyping), the state remains recorded as Not Ready. A human must log an explicit, time-bound waiver on record.

## Autonomy Level Guardrails
Planning and architecture agents must remain restricted to Suggest or Draft autonomy modes. Never run planning agents in Execute mode or FastMode until humans approve Spec and Blueprint quality.