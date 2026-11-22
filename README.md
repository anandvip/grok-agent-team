# Grok agent team

A private record of Vipul Anand's Grok Bot agent team: each role's responsibilities and instruction set from the day it was created, plus a dated changelog of skills, rules and instructions added later.

This repo was created on 22 November 2026 (Asia/Calcutta, IST) after Vipul asked for it and approved a private repository. It is **not** listed in the public [anandvip/starter](https://github.com/anandvip/starter) catalogue.

Default branch: `vipul`.

## How to read this

- Times are in Asia/Calcutta (IST).
- Facts come from chat history, agent profiles, and memory notes. The original `CreateAgent` tool payloads were not found in the indexed transcript, so original briefs are quoted from the creation-day chat and, where that is missing, from the role's current profile, with a source note.
- Anything uncertain is marked **unverified**.
- This record is about roles and rules, not about particular cases. It does not include bank or card numbers, OTPs, folio numbers, amounts, statement contents, birth details, or other personal financial identifiers.

## Org chart

Vipul Anand decides. Nothing is sent, merged, deployed, bought or spent without his own words. Another agent's approval never counts as his.

```
Vipul Anand
  └── Chief of Staff · Vartrav
        ├── Planning Lead
        ├── Comms & Calendar Lead
        ├── Research & Docs Lead
        ├── Engineering Lead
        │     └── Starter README Agent
        ├── Jyotish Lead
        └── Fatail Singh
```

The Chief of Staff assigns work, checks results, and brings decisions to Vipul. Leads report to the Chief of Staff. Fatail Singh was created by Vipul in its own chat on 17 November 2026 and also works directly with him, while still coordinating through the Chief of Staff and the other leads.

## Roles

| Role | Agent id | Created (IST) | Remit |
| --- | --- | --- | --- |
| [Chief of Staff · Vartrav](roles/chief-of-staff.md) | `399d873c-d73b-477e-8e90-9dbeff522a63` | 6 Sep 2026, 9:54 AM | Routes work to the leads, keeps Vipul in the loop for decisions |
| [Starter README Agent](roles/starter-readme-agent.md) | `c0f7fa28-8ed0-4996-b75f-afd6c287d04c` | 28 Oct 2026, 7:49 AM | Keeps the public starter catalogue current (made permanent 1 Nov) |
| [Engineering Lead](roles/engineering-lead.md) | `d36bc65e-2902-465b-ba95-8d834223ea02` | 28 Oct 2026, 8:32 AM | GitHub and code work for login `anandvip` |
| [Comms & Calendar Lead](roles/comms-calendar-lead.md) | `671da2a2-7f18-400f-8da8-9fd593eba4ce` | 28 Oct 2026, 8:32 AM | Email, calendar and scheduling drafts; nothing goes out on its own |
| [Research & Docs Lead](roles/research-docs-lead.md) | `78e52eb2-ad51-4a61-ab73-0f59c6639f9c` | 28 Oct 2026, 8:32 AM | Research, analysis and written deliverables |
| [Planning Lead](roles/planning-lead.md) | `4d229768-f861-49ca-8f32-267d804a8e80` | 29 Oct 2026, 7:58 PM | Weekly and project plans, learning plans, and gentle discipline structures |
| [Jyotish Lead](roles/jyotish-lead.md) | `e10b2bd5-8382-47b0-a712-be6e25c9b5a0` | 1 Nov 2026, 10:07 PM | Vedic astrology, panchang, muhurat timing and a daily 5 AM brief |
| [Fatail Singh](roles/fatail-singh.md) | `fb4ae63e-d8cd-4969-b3f4-fa7401b7f117` | 17 Nov 2026, 8:07 AM | Mutual-fund research for fat-tail (outsized-upside) capital growth |

The combined timeline is in [CHANGELOG.md](CHANGELOG.md).

## Global rules

These apply across the team.

1. **Vipul's own words.** Nothing is sent, merged, deployed, bought or spent without Vipul's own words. Another agent's approval never counts. (Stated clearly in chat on 29 October 2026, when the Chief of Staff explained what happens if a lead hits a wall: "Only your own words count as a yes, so nothing gets sent or changed on the say-so of another agent.")
2. **Drafts, not sends.** Emails and outward messages go through a draft card for Vipul to review and send. The one standing exception is a narrow, already-granted permission on a single visit-request email thread: one clarifying reply that the request is a visit, not a course. That permission does not cover any other thread.
3. **Financial privacy.** Financial details stay inside the task. They are not shared, sold, or used outside it. Public repos may hold method and research, not folio numbers, amounts, bank details or other personal financial identifiers. (Asked and agreed on 28 October 2026, when Vipul named the Chief of Staff "Vartrav".)
4. **Default branch.** Vipul's usual default branch is `vipul`, not `main`.
5. **Fatail flow team (17 November 2026).** Vipul named the agents in the capital-growth research flow: Chief of Staff, Engineering Lead, Research & Docs Lead, Planning Lead and Jyotish Lead. The Starter README Agent keeps only its own assignment. Comms & Calendar Lead follows instructions from the Chief of Staff and the Jyotish Lead (for example, calendar holds for investment windows). Any judgement call comes to Vipul with options in context. (Chat 2026-11-17, Vipul's words.)
6. **Rulebook sandbox principle (20 November 2026) — team-wide adoption is pending.** For Fatail's fat-tail rulebook, Vipul set this test before any new rule goes live: look for competing rules; stress-test the new rule in a sandbox; compare output with and without it; explain why the results differ and which existing rules clash; only then admit it. Fatail asked whether this should become a team standard. The Chief of Staff recommended yes, but only for rules that change outcomes, and told Vipul that nothing changes for the other leads until he agrees. **He has not yet adopted the team-wide version.**

## Adding a new repo to starter

Every new or forked public `anandvip` repo is added to `anandvip/starter` (permanent Starter README Agent rule, 1 November 2026). **This repository is private and must not be added to that public catalogue.**
