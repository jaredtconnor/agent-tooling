---
name: grok-pr-feedback
description: Works through review feedback received on your own pull request, locally. Turns each unresolved review thread and review summary into an item with the reviewer's comment, an assessment (agree, partly, disagree, question), the impact, the shape of the fix, and a drafted reply, in a local triage page. You mark each item fix and reply, reply only, dig in or skip; the agent fixes the picked ones and keeps the replies accurate, and you paste the replies on GitHub yourself after you push. Nothing is posted by the agent. Use when the user asks to go through, understand, assess, address, fix or answer review comments or feedback on their PR.
---

# Grok PR (feedback)

Understand each review comment on your PR, decide what to do with it, fix what you accept, and have a reply ready for every thread. Everything stays local: you commit, push and post the replies.

## When To Use

- "Go through the feedback on my PR", "what is this reviewer asking for", "help me answer these review comments", "address the review on PR 80".
- No reviewer comments yet: use `grok-pr-self`. Someone else's PR: use `grok-pr`.

## Process

Read `../grok-pr-core/references/process.md` (`CORE` is `../grok-pr-core` from this skill's directory) and run it with `mode: "respond"`, with these changes:

- **Step 1:** also run `python $CORE/scripts/grok_pr.py threads <pr-url> > "$WORK/threads.json"`. It lists unresolved review threads (thread id, path, current line, side, outdated flag, every comment) and review-level bodies; add `--all` for resolved ones.
- **Steps 3 and 5:** skip; leave out `chapters` and `structure`. The page shows each thread in Files at its line.
- **Step 6 is replaced:** make one item per unresolved thread, and one per review-level body that asks for something. For each, read the commented code at head and the callers it affects, then fill:
  - `thread`, `path`, `line`, `side`, `author`, `url` from `threads.json`, and `quote`: the reviewer's comment, verbatim. Summarize any later back-and-forth in `evidence`. Review-level items have no `thread`, `path` or `line`. For outdated threads, find where the code moved and use that line, or omit `line` if it is gone.
  - `assessment`: `agree`, `partly`, `disagree` or `question`. Disagreeing is fine when the code or tests show the reviewer is wrong; say why in `detail`.
  - `severity`: the impact if it is not addressed, not how strongly it was worded.
  - `detail`: for you only. When the comment is terse or ambiguous, open with what the reviewer most likely means, read from the code around it. Then the impact with a concrete input (what breaks, for whom), and your reasoning for the assessment.
  - `suggestion` and `proposal`: the fix and its shape, as in step 6 of `process.md`. A `disagree` or `question` item may have neither.
  - `reply`: the text the user pastes on the thread, per `comment-style.md` and in the user's voice when their instructions define one. Write it as if the fix is done: what changed and why, and the test that proves it; for `disagree`, the evidence and an alternative; for `question`, the answer. One to three sentences, no thanks or apologies.
  - `tldr`: what the feedback amounts to overall.
- **Step 7:** the canvas is optional. The verdict says how much of the feedback is accepted and what is left open.

After step 9, the user triages: Fix + reply, Reply only, Dig in or Skip, with an optional note or an edited reply per item. Then, in this order:

1. When they say go (or paste the "Copy handoff" text), follow "Handing off" in step 9. For each fixed item, update its `reply` in `guide.json` to match what actually changed (behavior, test names), and re-render. If the user edited that reply in the page, their edit wins; flag in chat anything the fix made inaccurate instead of rewriting it.
2. When the user has committed the fixes, or asks, put the short SHA in each fixed reply ("Fixed in `a1b2c3d`, ...") from `git log` on the PR branch, and re-render.
3. The user pushes, then copies each reply from its item (or all of them with "Copy replies", or `python $CORE/scripts/grok_pr.py replies "$WORK"`) and posts them on GitHub.

## Report

In chat: the served URL, each item as `assessment · path:line · title`, and what you recommend skipping and why. After a handoff: fixed (with test) or declined (with reason), and the dig-in answers in a sentence each. When the replies are final: the `replies` output.

## Stop Conditions

- The shared stop conditions in `process.md`.
- Never post replies, resolve threads or comment on the PR; `post` refuses respond guides anyway.
- Never commit, push or amend unless asked.
