---
name: review
description: Run bugbot and security-review strictly scoped to the branch diff (origin/dev...HEAD / dev...HEAD) for a GitHub issue across touched ~/projects/com.sierradata/* workspace repositories. Use when asked to run a bugbot and security review for an issue (e.g., "/review <issueNumber>" or "/review #<issueNumber>").
model: gemini-4-hydrogen-medium
---

# Review
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable); pass `model: "gemini-4-hydrogen-medium"` when launching `bugbot` and `security-review` subagents.

## 1. Trigger & Issue / Branch Resolution
**Objective:** Resolve the target GitHub issue, its touched workspace repositories, and its active branch(es) / PR(s) before running `bugbot` and `security-review`.

### Execution Procedure:
1. **Trigger Scope:**
   - Activate when asked to review an issue's code changes (for example, `/review <issueNumber>`, `/review #<issueNumber>`, `review <issueNumber>`, or `review <owner>/<repo>#<issueNumber>`; defaulting to `sierradata/com.sierradata.frontend` when only an issue number is provided).
   - *(Note on built-in `/review` collision: Cursor ships a built-in `~/.cursor/skills-cursor/review/SKILL.md` that prompts for Bugbot vs. Security Review when invoked as bare `/review`. Pass `<issueNumber>`—or invoke in natural language like `review 6585`—to run both `bugbot` and `security-review` for the issue.)*
2. **Resolve Touched Repositories & Branches / PRs:**
   - Inspect the GitHub issue body, comments (`Implementation Plan` and any linked plan gist), and linked PRs, plus local workspace repositories under `~/projects/com.sierradata/*` (ignoring `nodeskeleton` and non-git directories).
   - Identify every touched repository and its active branch for `#<N>` (for example, `feature/*<N>*`, `rework/<N>*`, or the linked PR's `head.ref`).
   - Confirm the target branch is checked out (or fetch and inspect `origin/dev...HEAD` / `dev...HEAD` against the repo's integration branch) without modifying unrelated working trees.

## 2. Scoped `bugbot` & `security-review` Execution
**Objective:** Run `bugbot` and `security-review` strictly scoped to the issue's branch diff (`origin/dev...HEAD` / `dev...HEAD`) across each touched workspace repository.

### Execution Procedure:
1. **`bugbot` Review (Diff-Scoped):**
   - Run **`bugbot`** (launching the subagent with `model: "gemini-4-hydrogen-medium"` when available) strictly against the issue branch diff (`origin/dev...HEAD` / `dev...HEAD` — or `<base>...HEAD` if branched from another integration branch) in each touched repository. Never review the whole repository.
   - Surface any bugs, edge cases, or logic defects found in the diff.
2. **`security-review` Review (Diff-Scoped):**
   - Run **`security-review`** (launching the subagent with `model: "gemini-4-hydrogen-medium"` when available) strictly against the issue branch diff (`origin/dev...HEAD` / `dev...HEAD` — or `<base>...HEAD` if branched from another integration branch) in each touched repository. Never review the whole repository.
   - Surface any security, authorization, or scope-isolation findings in the diff.

## 3. Handoff Report
**Objective:** Deliver a clear, actionable per-repository review summary for the issue.

### Execution Procedure:
1. **Report Per-Repository Findings:**
   - Issue number/URL, touched workspace repositories, branch name(s), and diff range reviewed (`origin/dev...HEAD` / `dev...HEAD`).
   - **`bugbot`** findings (file/line, severity, and summary, or `0 findings`).
   - **`security-review`** findings (file/line, severity, and summary, or `0 findings`).
   - Recommended next steps (for example, fix findings and re-run `/review <issueNumber>`, or proceed if clean).
