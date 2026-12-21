---
id: 01MACFAAFNQ6W2B3B9PNZ7MK95
created: 2026-12-21T14:15:33.621671Z
updated: 2026-12-21T15:15:09.541319Z
type: task
title: '[0.1] ADR: one asset register — every machine is an asset built from its sources, and any asset can hold findings'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2656
sprint: shmmcvn
comments:
- id: 01MACJ39AH66PAJ54EQRS7GCYZ
  author: Steve Vine
  at: 2026-12-21T15:04:08.785237Z
  text: 'Drafted as ADR 0202 (Proposed), decisions/0202-one-asset-register.md, in draft PR #2646 (https://github.com/RootCause-IT/compass/pull/2646). It''s docs only, with no auto-merge. It merges only when Steve accepts it, after the five "calls made in drafting" are confirmed or changed: expiry 14 days plus retirement 30; endpoint owner defaults to the IT owner; endpoints, images and repositories reviewed by rule, not one by one; servers and cloud resources keep Discovered; a new "Code and images" view.'
- id: 01MACJQEK5R960A9SSW6XYXAGG
  author: Steve Vine
  at: 2026-12-21T15:15:09.541131Z
  text: 'Steve accepted ADR 0202 as written on 21 Dec, including all six drafting calls and §4a, transient machines. Merged to main in #2646 and added to CLAUDE.md''s key ADRs. Task left in To do for Steve to close.'
assignee: steve
label:
- brief
priority: high
task_status: todo
---
**Route stage 0: decide.** First of two ADRs for the Inventory and Vulnerabilities redesign agreed in conversation on 21 Dec 2026.

**The decision to record**
- Every kind of machine or code is an asset of one register, with a kind: endpoint (laptop, desktop, mobile), server, cloud resource, container image, code repository, network device. Today's split is technology assets, which can hold vulnerabilities, versus devices, which can't, plus Unmatched for images, repositories and cloud accounts. That split ends. Data assets stay their own register, linked to the assets that hold them.
- Sources contribute **observations**, never assets. Compass joins them into one asset by identity: serial number, Entra ID device ID, agent ID, cloud resource ID or host name. It does that only when certain; otherwise it raises a "Same asset?" suggestion. This is the Devices pattern (ADR 0195), applied to every kind.
- An asset retires itself when every source that should see it has stopped. A source's health (current, stale or broken) is part of every asset it feeds.
- Owner, criticality, environment and business service come from rules (tags, groups, OUs, primary user); people handle exceptions. Discovered becomes "what no rule covers".
- **Any asset can hold findings**, so every finding has a home: Unmatched shrinks to genuinely unidentified targets.
- Screens still group by kind: Devices stays the fleet view of endpoints.

**Done when**
An ADR is written and accepted that supersedes or amends the relevant parts of ADRs 0072, 0108, 0195 and 0199. It says what happens to today's references (AST-, DEV-, SFT-) and to the Unmatched tab.

Held: no code until Steve says.