# Grok process (shared)

The steps every grok skill runs. The calling skill (`grok-pr`, `grok-pr-self`, `grok-pr-feedback`) sets `mode` and adds or replaces steps where it says so. Review mode runs every step, because the reader is ramping up on someone else's change. Self and respond modes skip the walkthrough (steps 3 and 5) unless the user asks for it: the author already knows the change, and the page opens on the findings.

## 0. Setup

- `CORE` is the `grok-pr-core` skill directory, next to the calling skill's directory. The script is `$CORE/scripts/grok_pr.py`; use `python3` where `python` is not on PATH.
- Keep every artifact in a work directory outside the reviewed repo: `WORK=~/Documents/pr-guides/<repo>-<pr-or-branch>`, unless the user's instructions name a folder for PR review guides.
- Scrutiny: `python $CORE/scripts/grok_pr.py config --repo <repo>` prints the effective preset. It comes from `~/.config/grok-pr/config.json`, then the repo's `.grok-pr.json`: `scrutiny` is `light` (default), `standard` or `strict`, and `minSeverity` or `autoAccept` override the preset. Report only findings at or above `minSeverity`; `autoAccept` severities start accepted in the page. Respond mode ignores the preset: every reviewer comment starts undecided, except `disagree` and `question` items, which start as reply only.

## 1. Gather context

- PR metadata: `gh pr view <n> --json number,title,body,author,baseRefName,headRefName,headRefOid,url,commits,files,closingIssuesReferences`
- Diff, GitHub: `gh pr diff <n> --color=never > "$WORK/pr.diff"`. Local branch: `git diff --find-renames --output="$WORK/pr.diff" <base>...<head>`. The script also reads the UTF-16 files Windows PowerShell 5 redirection produces.
- Linear review URL: resolve it with the Linear MCP `get_diff` tool to the repo and PR, then fetch as above.
- Issues: collect keys from the title, branch, body and commits (`ABC-123`, `#45`). Linear: `get_issue` plus `list_comments`. GitHub: `gh issue view <n> --comments`. Read acceptance criteria and the discussion, not just the title.
- Commits: `git log --reverse --format='%h %s%n%b' <base>..<head>`. Fixup and revert commits show where the author struggled.
- Code: read the head version of each non-trivial changed file (`git show <head>:<path>` when the branch is not checked out) and the callers of changed symbols (LSP references when available). The diff alone hides broken callers.
- Repo rules: AGENTS.md and the coding standards, testing and git workflow docs it points to. Findings cite them.

## 2. Distill intent before judging code

Write `intent.statement` (one or two sentences) using the issue first, then the PR body, then commits. Extract testable `intent.criteria`. With no issue and no description, set `source: "inferred"`, add a quality signal, and do not invent requirements.

## 3. Map the diff into steps (review mode)

Run `python $CORE/scripts/grok_pr.py hunks "$WORK/pr.diff"` to list hunk IDs (`path#N`).

Order chapters as a story, not by file:

1. the core behavior change
2. callers and wiring that adopt it
3. tests that prove it
4. mechanical changes last, in one chapter: renames, formatting, generated files, lockfiles

Title each chapter after the idea ("Share one retry policy across HTTP clients"). The summary says why the step exists and what to check, in one to three sentences. Each hunk belongs to one chapter; aim for 3 to 8 chapters. Reference a whole file by path when all its hunks belong together.

## 4. Check the code against the intent

Give each criterion a status (met, partial, missing, unclear) and evidence: a chapter, a test name or `path:line`. Changes no criterion explains become `scope` findings.

## 5. Describe the structure (review mode)

List structural changes: added or removed types and public members, signature changes, new dependencies between modules, data-flow, schema and contract changes. Add a Mermaid diagram only when the shape changed (new component, new call path, changed data flow). Prefer the new path as a flowchart with changed nodes marked by `classDef`, or a before/after pair. Keep each diagram under about 15 nodes and quote labels containing punctuation.

## 6. Find problems, one category per pass

| Category | Look for |
| --- | --- |
| correctness | logic errors; null, empty and boundary cases; concurrency; broken callers; behavior changes outside the intent |
| syntax | build, typecheck and lint results. Run the repo's checks on the head when it is checked out (or in a temporary `git worktree`) and fast enough; record each run in `verification`. Otherwise leave `quality.compiles` as `unchecked`. |
| performance | allocations, queries or IO inside loops; complexity changes; N+1 access; unbounded caches or collections |
| design | wrong layer, a second convention for an existing pattern, leaky abstractions, needless indirection, contract changes |
| tests | changed behavior without tests, bug fixes without a regression test, tests that assert implementation details |
| security | injection, unvalidated input, secrets or PII in code or logs, missing authorization |
| scope | unrelated edits, refactor mixed with behavior change |
| standards | violations of the repo's written conventions: AGENTS.md, coding standards, PR and commit rules (always cite the rule) |
| docs | comments or docs made stale by the change |

Every finding needs a severity, `path` and `line` on the side where the problem lives, a short `title` for the page, and a `detail` and `suggestion` written as the PR comment itself. Read [comment-style.md](comment-style.md) before writing any: the failure as a chain with real values, why it matters, the fix in one sentence, one to four sentences in total. Put how you know (test runs, commands, which callers you read) in `evidence`, which the page shows but never posts. Set `confidence: "inferred"` unless you confirmed it by reading the callers and tests or by running code. Skip style nits the repo standards do not require.

Add a `proposal` with the expected shape of the code to every blocker and major, and to any design, tests or scope finding whose fix is structural: a refactor, a moved responsibility, a new method boundary, a missing test. Write the shape, not a full patch: real names from the repo, signatures and the lines that decide the behavior, `// ...` for bodies that do not matter. When it rewrites existing code, set `replaces: [start, end]` (head line numbers) so the page shows current against expected. When it adds code elsewhere, such as a new test, set `path` to where it goes. Put setup caveats in `note` (for example, which existing helper a test must use to build its fixture). Check that every API the proposal calls exists; if you could not, say so in `note`. Skip proposals for nits and for fixes the `suggestion` already states in full.

For PRs over roughly 1,500 changed lines, give each chapter's findings pass to a subagent with the intent, the chapter's hunk IDs and the category table, then merge and dedupe.

## 7. Fill the canvas and the verdict

Read `$CORE/assets/canvas.json` and give every item a status (pass, concern, fail, na, unchecked) with a one-line evidence note. Unverified is `unchecked`, never `pass`.

Write the verdict plainly. A PR that misses its issue, mixes concerns, or lacks a description or tests gets `prQuality: "poor"` and `request-changes` or `rethink`, with the reasons in `qualitySignals`.

When several findings share one root cause, write `reviewBody`: the post-level comment that proposes the single change removing all of them (see the style guide). Leave it out when findings are independent.

## 8. Render

Write `$WORK/guide.json` following [guide-schema.md](guide-schema.md), with the calling skill's `mode`, then run:

```bash
python $CORE/scripts/grok_pr.py render "$WORK/guide.json" "$WORK/pr.diff" --repo <repo> --ref <headRefOid> --no-open
```

`--repo`/`--ref` let the page show source lines around findings on unchanged lines or in files the PR does not touch; if the head commit is missing locally, `git fetch origin pull/<n>/head` first. Omit both when no checkout exists; those findings then render without code. `--repo` also picks up the repo's `.grok-pr.json`. The script writes `index.html` next to `guide.json` (`--out` changes that). Exit code 2 lists schema errors: fix `guide.json` and rerun. Treat `WARN` lines about unnarrated hunks as defects unless intended.

## 9. Serve for triage

Start the server in the background; it runs until stopped:

```bash
python $CORE/scripts/grok_pr.py serve "$WORK"
```

It opens the page on `http://127.0.0.1:<port>/` and saves every decision and note to `$WORK/decisions.json`. Tell the user the URL and wait while they triage. Stop the server when the user is done.

Triage choices per item (`decisions.json` `status`):

| Status | review | self | respond |
| --- | --- | --- | --- |
| `accepted` | post it | fix it | fix it, then reply |
| `reply` | | | reply only, no code change |
| `dig` | | explain more before deciding | explain more before deciding |
| `skipped` | leave out | leave alone | leave alone |
| `pending` | undecided | undecided | undecided |

In self and respond modes each item can also carry a `note` for the agent ("fix it, but reuse `GuardHelper`", "what breaks if we keep it?").

Handing off (`grok-pr-self`, `grok-pr-feedback`): when the user says go, or pastes the page's "Copy handoff" text, run `python $CORE/scripts/grok_pr.py handoff "$WORK"` (skip it when the paste already holds the handoff). It lists the items to fix, the items to dig into, and the ones to leave alone, with the user's notes. Then:

- Fix: apply each `accepted` item in the working tree on the PR branch with the minimal change, follow the repo's conventions and the user's note, and run the tests that cover it. Do not commit or push unless asked. Report each as fixed (with the test) or declined (with the reason).
- Dig in: change no code. Read the code and its callers, then write the item's `dive` field in `guide.json`: the impact with a concrete input, and the fix options with their tradeoff, ending in a recommendation. Answer the note when there is one. Re-render so the page shows it under "Deeper look", and summarize in chat. The user decides again in the page.
- Undecided items: ask before acting on them.

Posting (`grok-pr` only): the page's post button, or `python $CORE/scripts/grok_pr.py post "$WORK" [--dry-run]`, creates one pending review on GitHub that the user submits there. A user can have only one pending review per PR; if one exists, posting fails until it is submitted or discarded. Self and respond guides never post; the server and `post` refuse them.

## The page

Tabs: Overview (TL;DR, intent and criteria, verdict, review summary comment, salient changes, risks, verification), Guide (one step at a time, narrative beside the diff, findings inline), Structure, Findings (Feedback in `respond`), Canvas (readiness gauge, overridable statuses), Files (a "Findings outside the diff" section with source excerpts, then every diff). Guide and Structure show only when the guide has chapters or structure. Review mode opens on Overview; self and respond open on Findings, with the verdict and readiness score in a strip above the list.

In Findings: `/` searches; filter by status, severity and category; `j`/`k` move; `y` accept (Post, Fix, or Fix + reply), `r` reply only (respond), `d` dig in (self, respond), `n` skip, `u` undo; `e` edits the posted comment (review), the reply and the note (respond), or the note (self); Enter opens the item in Files; the "step N" chip opens the guide step. Items show the impact, the "Deeper look" once the agent has dug in, the fix and its "Expected shape" (current against expected when it replaces lines, else the code to add), the proposed reply in `respond`, and the user's note. The copy button on each item copies the comment as it would post (review), the fix as agent instructions (self), or the reply to paste on the thread (respond), never the title or evidence. "Copy handoff" (self, respond) copies the triage as agent instructions, with the path to `guide.json` when the page was opened from disk. "Copy replies" (respond) copies every reply marked to send, each with its thread link.

Keys elsewhere: number keys switch tabs; in the Guide `j`/`k` move between steps and `r` marks a step reviewed. Reviewed state and canvas overrides persist in the browser; triage decisions and notes persist in `decisions.json` when served, else only in the browser, so a page opened from disk hands off through "Copy handoff". Highlight.js and Mermaid load from jsDelivr; offline, code renders plain and diagrams show their source.

## Shared stop conditions

- The diff cannot be fetched (no access, unknown PR): stop and name the failing command.
- Never submit a review, approve, request changes, resolve threads or edit the PR. Posting creates a pending review only, only from review mode, and only from the user's click or an explicit request to post.
- Do not switch branches in a working tree with uncommitted changes; read with `git show` or build in a temporary worktree.
