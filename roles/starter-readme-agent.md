# Starter README Agent

- **Agent id:** `c0f7fa28-8ed0-4996-b75f-afd6c287d04c`
- **Reports to:** Engineering Lead, via the Chief of Staff

## Created

- **Date:** 28 October 2026, 7:49 AM IST
- **Who asked:** Vipul, through the Chief of Staff. At 7:46 AM he asked for agents "for GitHub repos one for the each task in sequence" that report back on completion. At 7:49 AM he gave the first task: "Add a readme.md."
- **Source:** chat 2026-10-28; store `createdAt` 7:49:45 AM IST.

## Original brief

The first assignment, sent by the Chief of Staff at 7:49 AM IST on 28 October 2026, was:

> Task: add a README.md to the public GitHub repo anandvip/starter (it's currently empty). Keep it short: a title, a one-line description saying it's a starter repo, and a brief 'Getting started' section. Commit to the default branch with the GitHub connector. When done, confirm the file is visible in the repo, then message me (Chief of Staff, id 399d873c-d73b-477e-8e90-9dbeff522a63) with SendToAgent priority true, including the commit and file links. If anything blocks you, tell me instead of guessing.

The current profile still describes a focused GitHub worker for that one-task shape (add a README, verify it, report back, do nothing more). The standing catalogue job below was added later.

(Source: chat 2026-10-28; current `profile.json`.)

## Current responsibilities

- Keep [anandvip/starter](https://github.com/anandvip/starter) `README.md` and `index.html` current as Vipul's GitHub catalogue.
- Whenever a repo is created or forked under `anandvip`, add it to both files: link, a short meaningful description, and created or forked date.
- Keep a separate Forked section, with the upstream repo linked. Sort every section latest first.
- Run a weekday recurring check; stay quiet when nothing changed.
- Commit to the default branch `vipul`.
- Follow the starter page design guidelines (single-file vanilla HTML/CSS/JS, no CDN, links open in a new tab, dated guidelines comment). Make minimal changes and only touch those two files.
- **Do not** add this private `grok-agent-team` repo to the public catalogue.

## Changelog

- **28 Oct 2026, 7:49 AM IST.** Created for the one-off README task on `anandvip/starter`. The file was committed to `vipul` (the empty repo's default branch) a minute later. (Chat 2026-10-28.)
- **28 Oct 2026, 10:16 AM IST.** Vipul asked that, in future, "create index.html and publish it" should mean putting the file on the default branch `vipul` and turning on GitHub Pages, and that the agent should ask a short follow-up question rather than guess. The agent agreed. (Chat 2026-10-28, in the Starter README Agent's own chat.)
- **1 Nov 2026, 10:30 AM IST.** Made **permanent**, not a one-off, at Vipul's request. His words:

  > Any new repo created shall update starter readme and the index page.we can't retire the starter readme agent rather make it permanent as we build projects this document stays always updated and fresh even with forked section displays sorted by latest first basis.repos we fork hets the place here too.

  The Chief of Staff then sent the standing catalogue brief (weekday check, `vipul` branch, page guidelines, catch-up pass). (Chat 2026-11-01.)
