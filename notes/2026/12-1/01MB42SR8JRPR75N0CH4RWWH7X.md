---
id: 01MB42SR8JRPR75N0CH4RWWH7X
created: 2026-12-30T18:18:34.130989Z
updated: 2026-12-30T18:37:20.448248Z
type: task
title: Vulnerabilities, Inventory summary, Checks and Dashboard pages load in seconds
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2772
sprint: st5307n
assignee: steve
label:
- bug
priority: medium
task_status: active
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