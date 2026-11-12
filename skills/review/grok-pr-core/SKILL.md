---
name: grok-pr-core
description: Shared engine for the grok-pr, grok-pr-self and grok-pr-feedback skills (renderer, local triage server, agent handoff, GitHub posting for review mode, schema, comment style, scrutiny config). Not a workflow on its own; use one of those three skills, which send you here for the shared steps.
---

# Grok PR core

Shared tooling for three skills that sit next to this directory:

| Skill | Mode | For | Page | Output |
| --- | --- | --- | --- | --- |
| `grok-pr` | `review` | someone else's PR, or ramping up on one | full walkthrough: guide, structure, findings | a pending GitHub review |
| `grok-pr-self` | `self` | your own branch or PR before you ship it | findings with the grade on top | fixes in the working tree |
| `grok-pr-feedback` | `respond` | review comments on your PR | feedback items with impact, fix shape and reply | fixes, plus replies you paste by hand |

## Contents

- [references/process.md](references/process.md): the shared steps (setup, context, intent, chapters, structure, findings, canvas, render, serve, the page). Each skill says which steps it changes.
- [references/guide-schema.md](references/guide-schema.md): `guide.json` fields, including `respond` items.
- [references/comment-style.md](references/comment-style.md): how anything that gets posted is written.
- `scripts/grok_pr.py`: `hunks`, `render`, `serve`, `post`, `handoff`, `replies`, `config`, `threads`. Standard library plus `gh`. Run with `--help`.
- `assets/template.html`, `assets/canvas.json`: the page and the review-canvas checklist.

## Config

One config for all three skills: `~/.config/grok-pr/config.json`, then a repo's `.grok-pr.json` on top. `scrutiny` is `light` (default: report major and up; blockers and majors start accepted), `standard` (minor and up) or `strict` (everything; nothing starts accepted). `minSeverity` and `autoAccept` override the preset. Respond mode ignores the preset, because every reviewer comment needs a decision. `grok_pr.py config --repo <repo>` prints the effective values.
