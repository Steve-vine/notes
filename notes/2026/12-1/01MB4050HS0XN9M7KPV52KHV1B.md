---
id: 01MB4050HS0XN9M7KPV52KHV1B
created: 2026-12-30T17:32:17.337104Z
updated: 2026-12-30T18:27:09.050407Z
type: task
title: Inventory, Actions and Containers pages load in seconds again
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2767
sprint: st5307n
assignee: steve
label:
- bug
priority: high
task_status: active
---
## Why

Since 29 Dec several production pages have become much slower. Some now fail with gateway timeouts: 8 between 15:14 and 17:26 on 30 Dec, on production v0.70.0.

Slowest requests per page (production API's "held a database connection for a long time" warnings):

| Page (request) | Normal, 23–29 Dec | Now |
|---|---|---|
| Inventory (`/api/v1/inventory/figures`) | 6–13 s | 30 s on the morning of 30 Dec; 73–198 s at 17:26 |
| Actions (`/api/v1/actions`, incl. `mine=true`) | 10–24 s | 83–145 s from 29 Dec ~17:00; 90–218 s on 30 Dec |
| Containers register (`/api/v1/containers/register`, group=technology) | 5–23 s | up to 65 s |
| Inventory devices (`/api/v1/inventory-devices`) | 6–15 s | 16–29 s |
| Access coverage (`/api/v1/coverage-proposals`) | — | one 60 s timeout, 30 Dec 15:54 |

The slowdown started before v0.70.0, so it isn't caused by COM-2765 or COM-2766. The Actions slowdown dates from 29 Dec afternoon, on v0.69.0.

Possible causes, not yet checked:
- Data growth since the ADR 0202/0203 asset model: more assets (images, repositories, cloud accounts, endpoints), ~66k vulnerabilities, findings per machine.
- These pages reading while software matching writes to the same rows.
- An unindexed or N+1 query in the figures, actions or register code.

## What changes for people

The Inventory, Actions and Containers pages open in a few seconds, as they did before 29 Dec. No page times out.

## Done when

- For each slow request, the cause is found and named: the query or queries, measured at production's size (a copy of production's row counts, or the production database read-only through a safe path).
- Each is fixed. At production size, each of the requests above answers in under 5 s (Inventory figures and Actions under 3 s), measured before and after.
- They stay fast while software matching runs on the matching lane (COM-2765).
- After release: no "held a database connection for a long time" warning over 10 s on these paths for 48 h, and no gateway timeouts on them.

## Scope (implementation)

- **Independent** unless the fix needs an index migration, in which case it joins the chain (say so).
- Start from the production API's slow-request warnings in Datadog (kube_namespace:compass-prod, kube_container_name:api, attributes @path / @held_seconds).
- Profile each request locally at production scale: EXPLAIN ANALYZE, query count per request.
- Common suspects: per-row lookups (N+1) over assets and vulnerabilities; counting every finding to build figures; actions sources that scan all vulnerabilities or assets per request (ADR 0055 action sources).
- Don't change what any page shows; tests compare.