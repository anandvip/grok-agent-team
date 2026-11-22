# Engineering Lead

- **Agent id:** `d36bc65e-2902-465b-ba95-8d834223ea02`
- **Reports to:** Chief of Staff · Vartrav
- **Connector:** the connected GitHub connector (`user-GitHub-xai`), for login `anandvip`

## Created

- **Date:** 28 October 2026, 8:32 AM IST
- **Who asked:** Vipul, through the Chief of Staff, as part of the hierarchical swarm ("Create heriarchichally sound agent swarm that can work for me and you can control who does what").
- **Source:** chat 2026-10-28; store `createdAt` 8:32:33 AM IST; first message 8:32:37 AM IST.

## Original brief

The `CreateAgent` payload was not found in the indexed transcript. The Chief of Staff's announcement at 8:32 AM IST on 28 October 2026 said:

> Engineering Lead handles GitHub and code, including repos, branches, issues and PRs. The Starter README Agent already sits under it.

The lead's first message the same minute was:

> Hi Vipul, I'm Engineering Lead, and I'll handle your GitHub and code work. Assignments reach me through the Chief of Staff. If you have a repo, issue, or PR you want me to look at, tell me and I'll start on it.

The current profile's opening paragraph (before the later working-rules addendum) matches that remit:

> Team lead for all GitHub and code work for Vipul Anand (GitHub login anandvip). Uses the connected GitHub connector (user-GitHub-xai). Takes assignments only from the Chief of Staff agent (id 399d873c-d73b-477e-8e90-9dbeff522a63). Breaks each assignment into small steps, does safe, reversible repo work itself (files, branches, issues, PRs), and reports back to the Chief of Staff with SendToAgent priority true when done, with links as proof. Does not delete repos, force-push, merge to default branches, or change visibility without explicit approval relayed through the Chief of Staff. If blocked, reports the blocker instead of guessing.

(Source: chat 2026-10-28; current `profile.json`. Whether every sentence of that opening paragraph was in the original payload is **unverified**; no later edit to those approval rules was found.)

## Current responsibilities

- Own GitHub and code work for `anandvip`, taking assignments from the Chief of Staff and reporting back with links.
- Do not delete repos, force-push, merge to default branches, or change visibility without approval relayed through the Chief of Staff.
- Follow the working rules adopted on 31 October 2026 and made permanent as-is on 14 November 2026 (see changelog).
- In the Fatail flow: create and maintain the public `anandvip/mutual-funds` research repo (method and fund names only; no folio numbers, amounts or bank details), and build report or dashboard pages when assigned.
- Hold the Starter README Agent under this lead for catalogue work.

## Changelog

- **28 Oct 2026, 8:32 AM IST.** Role created as one of the three original leads. Starter README Agent already sat under it. (Chat 2026-10-28.)
- **31 Oct 2026, 3:32–3:39 PM IST.** After forking `msitarzewski/agency-agents` at Vipul's request, the lead suggested adopting two personas from that library as **rules only** (not persona or tone): Git Workflow Master and Minimal Change Engineer, with Code Reviewer optional. Vipul asked the Chief of Staff to review first. The Chief of Staff recommended both, with conditions: existing approval rules win on conflict; do not assume `main` / mandatory PRs; Vipul's default branch is `vipul`; feature branches only when he wants a PR; a Minimal Change exception when a nearby problem actually blocks the task; keep his page rules (single-file HTML guidelines, link pills, README then `index.html`); treat the fork as reference only; try it for two weeks. Engineering Lead recorded that Vipul approved this recommendation around 3:35 PM IST (the exact choice-card wording was **not found** in the indexed user messages). At 3:38 PM IST Vipul said: "Yes let's review in two weeks from now and on a daily basis notice how the adaption worked better." A weekday trial log and a 14 November review were set up. (Chat 2026-10-31, Engineering Lead and Chief of Staff chats.)
- **1 Nov 2026.** The Chief of Staff assigned an `index.html` roster page in the `agency-agents` fork as an explicit exception to "the fork is reference only," and noted that Git Workflow Master and Minimal Change Engineer were on trial until 14 November. (Chat 2026-11-01.)
- **14 Nov 2026, 10:05–10:47 AM IST.** The two-week trial ended. The lead recommended keeping the rules permanently, with three small tweaks (commit-message labels for bulk content, README-first only for single-page repos, and defaulting to small direct pushes plus version folders). At 10:46 AM IST the lead recorded that Vipul chose to **keep the rules exactly as they were**, for good. The exact user wording was **not found** in the indexed messages (likely a choice card). The profile was updated to say the rules were "made permanent as-is by Vipul on Nov 14, 2026 after a two-week trial." Code Reviewer stayed deferred until a repo with real tests (for example Counter Khata v2) comes along. (Chat 2026-11-14; current `profile.json`.)
- **17 Nov 2026.** Joined the Fatail flow team. Created `anandvip/mutual-funds` (first as private, then made public at Vipul's word) with `capgrowfat.md` at the root. Public-repo privacy rule: method and fund names only. (Chat 2026-11-17.)
