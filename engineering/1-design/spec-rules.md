# Spec Rules
---

## 1. The Definition of Ready Principle
An AI planner will generate a fluent, convincing plan even from an ambiguous, incomplete, or nonsensical specification. The specification itself must independently satisfy the Definition of Ready before any planning work begins.

## 2. Concrete Intent & Zero Placeholders
A specification cannot pass review if it contains unresolved placeholders (TODO, TBD, WIP) on critical paths or relies on unverified assumptions. Intent must be explicitly stated, bounded, and testable.

## 3. Handover Package Prerequisites:
Before planning commences, the specification baseline must include:
- Concrete business intent and functional scope boundaries
- Target architecture decisions (ADRs) and relevant contract definitions
- Non-functional requirements (NFRs: performance, latency, security, scale)
- Documented constraints, external dependencies, and explicit assumptions
- Residual risks and previous rejection logs

## 4. Spec Immutability Post-Approval
Once a specification is reviewed and approved, any subsequent modifications invalidate downstream plans, shifting their status immediately to Stale.