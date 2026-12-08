---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along many potential axes, Runs all reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---
Before starting a review, use `ask_user_question` to ask which review types to include. Allow multiple selections. For each selected review type, use its corresponding skill; do not run review types the user did not select.

Options:
- Standards Review — recommended by default; use the `standards-review` skill.
- Spec Review — recommended by default; use the `spec-review` skill.
- Security Review — recommended by default; use the `security-review` skill.
- Human Review — not recommended by default; use the `human-review` skill.
- Mutation Review — not recommended by default; use the `mutation-review` skill.

The review can be done using a hunk session if it exists, see skill hunk-review for interacting with hunk, this may also be done against a PR in azure devops or just against code on the local branch, if unsure from the prompt ask for clarity from the user
when reviewing a PR in azure, use the `azure-devops` skill.

All reviews need to be run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

Capture the diff command once: `git diff <fixed-point>...HEAD` (three-dot, so the comparison is against the merge-base). Also note the list of commits via `git log <fixed-point>..HEAD --oneline`.

Before going further, confirm the fixed point resolves (`git rev-parse <fixed-point>`) and the diff is non-empty. A bad ref or empty diff should fail here, not inside two parallel sub-agents.

### 2. Spawn all reviews sub-agents in parallel

Issue all sub-agent calls together, in the foreground, and aggregate the reports they return.

### 3. Aggregate

Present the findings under a logical title, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the axes are deliberately separate.

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

Check for an existing hunk session, if it exists update it with only the files needed for human review plus any that have comments from the other reviews, ensure it's clear in each comment which reviewer the comment came from,
if it doesn't exist ask the user if they want to create a hunk session and then update it as above.

## Why many axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
