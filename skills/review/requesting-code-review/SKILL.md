---
name: requesting-code-review
description: Use when completing tasks, implementing major features, or before merging to verify work meets requirements - dispatches code-reviewer subagent to review implementation against plan or requirements before proceeding
---

# Requesting Code Review

Dispatch code-reviewer subagent to catch issues before they cascade.

**Core principle:** Review early, review often.

## When to Request Review

**Mandatory:**

- After each task in subagent-driven development
- After completing major feature
- Before merge to main

**Optional but valuable:**

- When stuck (fresh perspective)
- Before refactoring (baseline check)
- After fixing complex bug

## How to Request

**1. Get git SHAs:**

```bash
BASE_SHA=$(git rev-parse HEAD~1)  # or origin/main
HEAD_SHA=$(git rev-parse HEAD)
```

For uncommitted work, review the working tree instead (`git diff HEAD`).

**2. Dispatch a reviewer subagent with the brief below:**

| Harness | How |
| --- | --- |
| Pi (pi-subagents) | `subagent` tool, agent `reviewer` (read-only, no shell or git). Save the diff first, e.g. `git diff $BASE_SHA $HEAD_SHA > /tmp/review.diff`, and name that file in the brief; reviewer cannot read committed ranges itself. For a risky design or plan rather than a diff, use agent `oracle` instead. |
| Claude Code | Task tool, `code-reviewer` subagent type (`agents/specialists/code-reviewer.md`); it can run git itself. |
| No subagent support | Do the review yourself in a fresh pass, reading the diff before your own notes. |

**Brief:**

```text
Review this change. Do not edit files.

What was implemented: {WHAT_WAS_IMPLEMENTED}
Requirements / plan: {PLAN_OR_REQUIREMENTS}
Range: {BASE_SHA}..{HEAD_SHA} (or uncommitted)  Diff: {DIFF_PATH}
Summary: {DESCRIPTION}

Check correctness against the requirements, edge cases, tests (present and
meaningful), regressions in callers, and needless complexity. Verify against
the code; do not guess.

Report:
- Strengths: what is solid, with evidence
- Issues: Critical / Important / Minor, each with file:line, evidence, and the
  smallest fix
- Assessment: ready to proceed, or what must change first
```

**3. Act on feedback:**

- Fix Critical issues immediately
- Fix Important issues before proceeding
- Note Minor issues for later
- Push back if reviewer is wrong (with reasoning)

## Example

```
[Just completed Task 2: Add verification function]

You: Let me request code review before proceeding.

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | awk '{print $1}')
HEAD_SHA=$(git rev-parse HEAD)

[Dispatch code-reviewer subagent]
  WHAT_WAS_IMPLEMENTED: Verification and repair functions for conversation index
  PLAN_OR_REQUIREMENTS: Task 2 from docs/plans/deployment-plan.md
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661
  DESCRIPTION: Added verifyIndex() and repairIndex() with 4 issue types

[Subagent returns]:
  Strengths: Clean architecture, real tests
  Issues:
    Important: Missing progress indicators
    Minor: Magic number (100) for reporting interval
  Assessment: Ready to proceed

You: [Fix progress indicators]
[Continue to Task 3]
```

## Integration with Workflows

**Subagent-Driven Development:**

- Review after EACH task
- Catch issues before they compound
- Fix before moving to next task

**Executing Plans:**

- Review after each batch (3 tasks)
- Get feedback, apply, continue

**Ad-Hoc Development:**

- Review before merge
- Review when stuck

## Red Flags

**Never:**

- Skip review because "it's simple"
- Ignore Critical issues
- Proceed with unfixed Important issues
- Argue with valid technical feedback

**If reviewer wrong:**

- Push back with technical reasoning
- Show code/tests that prove it works
- Request clarification
