---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
model: gemini-4-hydrogen-medium
---

> **Model Preference:** Run with **Gemini 4 Hydrogen Medium** (`gemini-4-hydrogen-medium`) when available (falling back to the active harness default if unavailable); pass `model: "gemini-4-hydrogen-medium"` when dispatching fact-lookup subagents.

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

### Interactive decisions

- Use `AskQuestion` (or the host's equivalent interactive form) for decisions and confirmations. Briefly explain the evidence first. Give each question a stable `Qn` across rounds, state the trade-off, and offer at least two meaningful choices. Put your recommendation first, labeled `(Recommended)`. Allow a custom answer via the form's built-in **Other**. Use multi-select only for compatible choices.
- Background workers without direct user chat: stop at the first unanswered round or confirmation. Send the coordinator the IDs, prompts, trade-offs, options, recommendation and selection mode. The coordinator presents the form and returns the user's answers by ID before work resumes.
- Only when the user-facing host lacks a suitable form, use numbered text (`❓ Qn`, choices, `➡️` recommendation) and invite a custom reply. Record the actual selection or custom answer separately from the recommendation. Skipped, dismissed or ambiguous answers remain open.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window (passing `model: "gemini-4-hydrogen-medium"` when available) to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
