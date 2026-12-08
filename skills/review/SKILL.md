---
name: review
description: Check out the feature branch(es) for a GitHub PR (/review <prNumber>) or the associated rework branch (/review rework <prNumber>) safely across ~/projects/com.sierradata/* workspace repos, guarding against dirty working trees and diverged local branches. Use when asked to review or check out a PR (e.g., "/review 1234", "/review rework 1234", or "/review owner/repo#1234").
---

# Review
---

## 1. Trigger & PR / Rework Resolution
**Objective:** Resolve the target Pull Request (and any linked multi-repo PRs) across workspace repositories, determine whether to check out the PR's feature branch or rework branch, and verify clean git state before switching branches.

### Execution Procedure:
1. **Trigger & Mode Resolution:**
   - **Default (Feature Branch Checkout):** `/review <prNumber>`, `/review #<prNumber>`, `/review <owner>/<repo>#<prNumber>`, `/review <prUrl>`, or `review <prNumber>`.
   - **Rework Mode (Rework Branch Checkout):** `/review rework <prNumber>`, `/review rework #<prNumber>`, `/review rework <owner>/<repo>#<prNumber>`, `/review rework <prUrl>`, or `review rework <prNumber>`.
   - *(Note on built-in `/review` collision: Cursor ships a built-in `~/.cursor/skills-cursor/review/SKILL.md` for Bugbot/Security Review. Pass a PR number or `rework <prNumber>`—or invoke via natural language like `review 1234` / `review rework 1234`—when checking out PR branches.)*
2. **Resolve Repository & PR Metadata:**
   - If `<owner>/<repo>` or a full GitHub PR URL is given, query that repository directly.
   - If only `<prNumber>` is given, search across the local workspace git repositories under `~/projects/com.sierradata/*` (ignoring `nodeskeleton` and non-git directories), checking `sierradata/com.sierradata.frontend` and sibling repos via GitHub (`gh pr view` / GitHub MCP `get_pull_request`) to locate the matching PR.
   - Read the PR's `head.ref`, `base.ref`, `title`, `body`, `state`, `isDraft`, and linked/referenced issue numbers (for example, `Fixes sierradata/<repo>#<N>` or `Part of sierradata/<repo>#<N>`).
3. **Resolve Multi-Repo & Mode-Specific Target Branches:**
   - **Default Mode (`/review <prNumber>`):**
     - Target the PR's `head.ref` branch (for example, `feature/issue-<N>-<short-slug>`) in its repository.
     - If the PR body or linked issue references sibling PRs in other workspace repositories (such as a `com.sierradata.backend` PR paired with a `com.sierradata.frontend` / `com.sierradata.mobile` PR for the same issue), resolve each sibling PR's `head.ref` so all relevant workspace repos can be checked out together.
   - **Rework Mode (`/review rework <prNumber>`):**
     - Check whether `<prNumber>` is already a rework PR (`head.ref` starting with `rework/`, aligned with `/rework`'s `rework/<issueNumber>-<short-slug>`, `rework/<issue1>-<issue2>`, or `rework/<primary-issue>-and-more` convention).
     - If `<prNumber>` is the original feature PR (or references `<issueNumber>`), search for the open/draft rework PR or remote branch matching `rework/<issueNumber>*` (or `rework/*<issueNumber>*`) linked to that issue across the workspace repositories.
     - If no matching `rework/` branch or rework PR exists yet, **stop and report that clearly** without switching branches.

## 2. Safety Checks, Fetch & Branch Checkout
**Objective:** Safely fetch remote refs and check out the resolved branch(es) across workspace repositories without ever losing uncommitted or diverged local work.

### Execution Procedure:
1. **Dirty Working Tree Guard (Mandatory):**
   - Before fetching or switching branches in each target repository (`~/projects/com.sierradata/<repo>`), run `git status --porcelain`.
   - If there are any staged, unstaged, or untracked changes, **do not** run `git reset`, `git checkout -f`, or discard changes. Stop for that repository and report the dirty files clearly so the user can commit or stash them first.
2. **Fetch Remote Refs:**
   - In each clean target repository, run `git fetch origin` (or `git fetch origin <branch>`) to ensure the latest remote branch state is available.
   - Verify `origin/<branch>` exists before attempting checkout.
3. **Safe Checkout & Fast-Forward:**
   - If the local branch does not exist, create and track it from `origin/<branch>` (`git checkout -b <branch> --track origin/<branch>`).
   - If the local branch already exists, check it out (`git checkout <branch>`) and fast-forward (`git pull --ff-only origin <branch>`).
   - If fast-forward fails due to diverged local commits, **stop and report** the divergence rather than force-updating.

## 3. Handoff Report
**Objective:** Confirm exact workspace state so the reviewer can immediately test or inspect the checked-out PR branch(es).

### Execution Procedure:
1. **Report Per-Repository State:**
   - PR number(s), URL(s), state (`Draft` / `Open`), and linked issue(s).
   - Target workspace repository path(s), checked-out branch name(s), base branch (`dev`, etc.), and `HEAD` commit SHA(s).
   - Any repositories skipped or blocked (dirty working tree, diverged local branch, or missing `rework/` branch) with exact next steps.
