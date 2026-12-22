---
id: 01MACFCNASG2E62WM0MYQV9B2N
created: 2026-12-21T14:16:50.265515Z
updated: 2026-12-22T10:54:42.910461Z
type: task
title: '[3.3] When a source stops covering an asset its findings become "No longer assessed", never Fixed, and coverage expires after N days unseen'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2669
sprint: shmmcvn
blocked_by:
- 01MACFD7N6SHRXD7ZV2YZFB6YB
comments:
- id: 01MACJXPBB1ARWYV88NPWBVD9S
  author: Steve Vine
  at: 2026-12-21T15:18:34.091393Z
  text: Track 2 (software and matching), once COM-2662 and COM-2663 from Track 1 are on main. Built by the Track 2 builder started 21 Dec.
- id: 01MADB8WVSENR818CMCACCHN79
  author: Steve Vine
  at: 2026-12-21T22:24:07.032951Z
  text: |-
    Merged: PR #2665 (24c756a7b). Migration 1069_no_longer_assessed.

    What changed
    - A source stops covering an asset when its Collection feed is switched off or removed, or when it hasn't seen the asset for the days on Inventory ▸ Settings ▸ Old information (14 to start). That is the same setting Devices use for stale answers, and the card now says it does both.
    - What that source had open there becomes **No longer assessed**: not open, not fixed, kept with its history, and counted in no figure. It has its own entry in the Register's State filter. Its reason and a Compass line on its timeline say when and why, for example "Nessus hasn't seen web-01 for 14 days (last on …)".
    - When the source comes back, a finding it still reports reopens as the same record. A finding it no longer reports closes as Fixed, with the reason "not seen since the source returned".
    - A failed read, a refused permission or a partial read still closes nothing.
    - A person can reopen a No longer assessed vulnerability or call it a false positive. A person's Accepted or False positive is left as it is.

    Calls worth knowing
    - The expiry shares the Old information days rather than adding a second setting.
    - It applies to every source, by when it last saw the asset.
    - A feed switched off takes effect at the next hourly pass.
    - "Inference picks those products up" waits on COM-2676, which isn't built yet. Until then, No longer assessed ones stay that way until a source sees them or a person acts.
    - No staging or production change is needed.
- id: 01MAEP796Y1HV7GN6SMC3PDDHV
  author: Steve Vine
  at: 2026-12-22T10:54:42.910252Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw:
    - Register State filter: "No longer assessed" first read 0. At 10:37 Compass moved 19 vulnerabilities there, and Open dropped from 916 to 899.
    - They were Nessus findings on assets Nessus stopped seeing more than 14 days ago. For example, VUL-116 (MS17-010) on COM-2384 pre-UAT app server:
      - The state reads No longer assessed.
      - Its timeline reads "Compass · 22 Dec 2026, 10:37 · No longer assessed: Nessus hasn't seen preuat-tidy-01.e2e.example for 14 days (last on 3 Dec 2026). Seen again, it reopens."
      - Sources reads "No longer seen since 22 Dec 2026, 10:37".
    - The endpoint baseline (COM-2681): taking a check out of the baseline turned its findings No longer assessed, reason "the check was taken out of the endpoint baseline. Seen again, it reopens."
    - The Inventory ▸ Settings ▸ Old information text was seen (14 days).

    Screenshots: ~/compass-uat/sprint-144/COM-2669/ (and COM-2681/03)
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 3: evidence and coverage.** Needs [3.1]. On the chain.

**Why**
Switching off Automox, or a laptop dropping out of it, must not close thousands of findings as fixed. And a source that hasn't seen a machine for months shouldn't count as checking it (MP-26215, 103 days unseen).

**Done when**
- A source switched off, removed, or no longer seeing an asset within the expiry (an Inventory ▸ Settings value, default 14 days) stops covering it.
- Its open findings there become **No longer assessed**: not open, not fixed, kept with their history. Inference picks those products up on its next pass, as Possible or Confirmed.
- If the source comes back and still reports a finding, it reopens as the same record; if it doesn't, the finding closes as "not seen since the source returned".
- A read that fails, or a refused permission, still closes nothing (today's rule).
- The Activity log says when and why coverage ended.