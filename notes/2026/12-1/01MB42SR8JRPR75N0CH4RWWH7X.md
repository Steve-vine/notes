---
id: 01MB42SR8JRPR75N0CH4RWWH7X
created: 2026-12-30T18:18:34.130989Z
updated: 2026-12-30T20:20:12.273758Z
type: task
title: Vulnerabilities, Inventory summary, Checks and Dashboard pages load in seconds
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2772
sprint: st5307n
comments:
- id: 01MB46BJSSF4ERDJFG0D628JSC
  author: Steve Vine
  at: 2026-12-30T19:20:44.089774Z
  text: |-
    Built and merged (PR #2749). Not released.

    **Fixed here**
    - Coverage agreement: judged the same advisory again and again. It now judges each distinct set of versions once (about 14,000 advisories come down to 900), and only what a tool checks.
    - Vulnerability figures: loaded whole records to count them. It now reads only the fields it counts.
    - Software map: repeated the same text comparison for every title. It now keeps the answer.

    **Measured on a copy of staging's data, one load each.** The After column includes the COM-2767 and COM-2771 changes.

    | Page | Before | After, while matching runs |
    | --- | --- | --- |
    | Coverage agreement | 29.5 s | 4.2 s |
    | Vulnerability figures | 5.0 s | 1.0 s |
    | Software map queue | 1.7 s | 0.9 s |
    | Software map products | 1.0 s | 0.8 s |

    Software map preview: 1.4 s (measured alone, without this change; no after figure).

    **Already quick, no change made.** On the same data, while matching runs: Discovered software 1.7 s, Checks 0.8 s, Vulnerability coverage 0.6 s, Security Feed products 0.3 s, Dashboard 0.2 s, Risk overview 0.2 s, Inventory summary 0.1 s, Vulnerability targets 0.1 s and their summary under 0.1 s. Their slow loads on production fit the database disk having run out of its speed allowance (details on COM-2767). That is inferred from the disk's figures and these timings, not tested on production.

    **Targets:** every page is under 5 s, and Dashboard, Risk overview and Inventory summary are under 2 s, on this data. Production has more data and a much slower disk, so check there after release.

    **Server agent:** no long requests from it between the 0.70.0 release (30 Dec 15:12) and 19:03 the same day.

    Nothing shown changes: responses before and after match. No production release before the COM-2768 watch ends, about 15:30 on 1 January.
- id: 01MB49RFBH19PC01W8H7MKT0JG
  author: Steve Vine
  at: 2026-12-30T20:20:12.273535Z
  text: |-
    Claude's pre-UAT on staging (ae9938eac, 30 Dec): **Passed**, except the coverage agreement: **Couldn't check**. Signed in as E2E Admin A, E2E Test Company.

    - Vulnerabilities ▸ Overview opens and shows its figures and charts.
    - Server answer times, one load each: software map queue 0.9 s, Checks 0.7 s, Security Feed products 0.5 s, Dashboard 0.2 s, Risk overview 0.2 s, Discovered software 0.2 s, Inventory summary 0.1 s, Vulnerability coverage 0.1 s, Vulnerability figures, software map products, Vulnerability targets and their summary each about 0.05 s or less.
    - Coverage agreement: answered at once, but E2E Test Company has almost nothing for it to compare. Steve: open it in Test Company, where it took 29.5 s before on a copy of this data and 4.2 s after.

    E2E Test Company is small, so check the times on production after release. Screenshot: ~/compass-uat/sprint-146/COM-2772/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
## Why

COM-2767 and COM-2771 cover the slow pages first noticed. A week of production's slow-request log (24–30 Dec) shows others that are just as slow and are in neither task.

Slowest requests (production API's "held a database connection for a long time" warnings; only slow requests are logged, so these are not averages over every load):

| Page (request) | Slowest seen | When |
|---|---|---|
| Vulnerability targets (`/api/v1/vulnerability-targets`) | 136 s | 30 Dec 17:37 |
| Vulnerability targets summary (`/api/v1/vulnerability-targets/summary`) | 127 s | 30 Dec (63 s on 29 Dec) |
| Software matching: products, queue, preview (`/api/v1/inventory/{company}/software-map/…`) | 89 s (queue) | 29 Dec; most often 26–27 Dec (products: 229 slow requests averaging 14 s on 26 Dec) |
| Inventory summary (`/api/v1/inventory/summary`) | 66 s, 10 slow requests averaging 34 s | 30 Dec (58 s on 29 Dec) |
| Vulnerability coverage (`/api/v1/vulnerabilities/coverage`, `/coverage/agreement`) | 47 s and 59 s | 29 Dec and 28 Dec (agreement 51 s on 29 Dec) |
| Vulnerability figures (`/api/v1/vulnerability-figures`) | 50 s | 29 Dec (9–12 s average on 24 and 28 Dec) |
| Security feed products (`/api/v1/security-feed/{company}/products`) | 43 s, 45 slow requests averaging 24 s | 26 Dec |
| Discovered software (`/api/v1/inventory/discovered/software`) | 39 s | 28 Dec |
| Checks (`/api/v1/checks`) | 39 s | 29 Dec (29 s on 30 Dec) |
| Dashboard (`/api/v1/dashboard`) | 14 s | 30 Dec |
| Risk overview (`/api/v1/risk-overview`) | 12 s | 30 Dec |

Not yet known: whether each is slow by itself, or only while another slow request or software matching is running.

## What changes for people

These pages open in a few seconds, and none times out. Nothing they show changes.

## Done when

- For each request above, the cause is found and named: the query or queries and the count per request, measured at production's size, alone and while software matching runs.
- Each is fixed, or shown to be slow only because of something another task fixes (say which).
- At production size each answers in under 5 s, and the Dashboard, Risk overview and Inventory summary in under 2 s, measured before and after.
- Nothing a page shows changes; tests compare.
- After release: no "held a database connection for a long time" warning over 10 s on these paths for 48 h, and no gateway timeouts on them.

## Scope (implementation)

- **Independent** unless an index migration is needed (then it joins the chain; say so).
- Measure together with COM-2767 and COM-2771 first: they may share causes, such as counting every vulnerability or asset per request.
- Start from Datadog: kube_namespace:compass-prod, kube_container_name:api, attributes @path / @held_seconds.
- Not included: server agent uploads (`/api/agent/…`). They held connections for minutes at a time until the morning of 30 Dec; none are in the log between the v0.70.0 upgrade (30 Dec ~15:12, COM-2766) and 18:15 that day. Check again when this task starts.
- Don't release before COM-2768's 48-hour watch ends (~1 Jan 15:30): a rollout restarts the workers.