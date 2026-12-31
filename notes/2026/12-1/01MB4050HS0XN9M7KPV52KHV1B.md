---
id: 01MB4050HS0XN9M7KPV52KHV1B
created: 2026-12-30T17:32:17.337104Z
updated: 2026-12-31T08:45:39.59197Z
type: task
title: Inventory, Actions and Containers pages load in seconds again
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2767
sprint: st5307n
comments:
- id: 01MB43C7X7KN8BH9M3V2XTR3AN
  author: Steve Vine
  at: 2026-12-30T18:28:39.975391Z
  text: |-
    Cause of the 26 Dec and 29 Dec slowdown found (30 Dec, read-only from Datadog). It is the production database's disk, not Compass's code.

    - The primary's volume (vol-031eb7bd05820097a) is gp2. gp2 has a small guaranteed speed plus a burst allowance.
    - Burst allowance (aws.ebs.burst_balance): 24–57% on 24–26 Dec, 0% from 26 Dec ~08:00 to 27 Dec ~04:00, 0% again on 27 Dec, 5–13% on 28 Dec, and 0% since 29 Dec ~12:00.
    - Time per read (system.io.r_await on that disk): 0.4 ms with allowance left, 17–30 ms at 0%. The disk is busy 73–97% of the time.
    - Reads barely changed (~150 a second, 4-hour averages). Postgres CPU is under 0.5 of a core. So the queries are waiting on disk, and every page slows together.

    Two parts to the fix:
    1. Disk: move the production database volumes to gp3 (3,000 reads a second guaranteed, no burst allowance). An infrastructure change: Steve's decision, not made.
    2. Code (this task, COM-2771 and COM-2772): the pages took 6–24 s even with allowance left, and their reads help drain it. Cutting what each page reads is still needed.
- id: 01MB45H92S8H0CJ5R74X2SBGP2
  author: Steve Vine
  at: 2026-12-30T19:06:22.169466Z
  text: |-
    Built and merged (PR #2748). Not released.

    **What was slow**
    - Inventory figures: worked out the servers' missing fixes twice in each load, and looked up the same software details repeatedly.
    - Actions: did full work on thousands of vulnerabilities and permissions that never reach the list, and built the list twice.
    - Inventory ▸ Devices: re-read the same rules and operating systems for every device.
    - All of them: Compass kept stopping to tidy its memory in the middle of building a large page. It now does that far less often.
    - Containers register: its own work is cheap (0.4 s) and is unchanged. Its slow loads on production come from the database disk (below).

    **Measured on a copy of staging's data, one load each**

    | Page | Before | After | After, while matching runs |
    | --- | --- | --- | --- |
    | Inventory figures | 4.2 s | 2.1 s | 1.8 s |
    | Actions | 7.3 s | 2.0 s | 1.8 s |
    | Actions, mine | 5.1 s | 1.6 s | 1.6 s |
    | Containers register | 0.4 s | 0.4 s | 0.4 s |
    | Inventory ▸ Devices | 2.7 s | 1.8 s | 1.7 s |

    Production holds more data than this and its database disk is far slower, so these are not production times. The last column also includes the COM-2771 and COM-2772 changes.

    **Nothing shown changes.** Responses before and after were compared and match, apart from the clock-based ages on Devices. New tests cover it.

    **Production's disk is the other half.** The database disk has had no spare speed allowance left since about midday on 29 December, so each read takes 17 to 30 ms instead of 0.4 ms. That fits the loads of a minute or more, and this code change does not fix it. Moving the disk to gp3 would; that is Steve's decision.

    **Still to check after release:** no request holds a database connection for more than 10 s over 48 hours. I would not expect that to pass on the current disk.

    The coverage suggestions timeout is fixed under COM-2771.
- id: 01MB49RD1D1EN91B6JZTB0CDAF
  author: Steve Vine
  at: 2026-12-30T20:20:09.901138Z
  text: |-
    Claude's pre-UAT on staging (ae9938eac, 30 Dec): **Passed**. Signed in as E2E Admin A, E2E Test Company.

    Actions and Inventory ▸ Overview open and show their figures and lists. Server answer times, one load each: Inventory figures 0.4 s, Actions 1.4 s, Actions (mine) 1.6 s, Containers register 0.4 s, Devices 0.2 s.

    E2E Test Company is small, so these are not production times. The check that matters is on production after release. Screenshots: ~/compass-uat/sprint-146/COM-2767/
- id: 01MB5H2S35B9NSQSTTZ3SF430X
  author: Steve Vine
  at: 2026-12-31T07:47:24.389059Z
  text: |-
    Production, 31 Dec (0.71.0). Steve reported Inventory Overview, Technology assets and Vulnerabilities not loading, and 96 jobs waiting in the general queue (Stuck).

    - 07:14 to 07:35 GMT: Postgres ran at its 2-core limit (about 0.1 core overnight). What caused it is not known.
    - From 07:30: gateway timeouts at 60 s. Connections were held for up to 281 s (inventory/figures), 266 s (containers/register), 234 s (vulnerability-targets/summary) and 168 s (vulnerabilities/overview, vulnerability-figures).
    - The general lane's two slots were held by two Azure discovery reads, which took 1,199 s and 558 s. Both completed at 07:39 and the lane moved again, with no restart.
    - 07:46 test with the database quiet (at most 0.15 core): inventory/figures 18.7 s and vulnerability-figures 21.8 s. Postgres was reading only about 0.4 to 2 MB/s. The gp2 volume has 0% burst balance and was doing about 134 reads/s.

    The disk is the main suspect for the 07:46 times. Not confirmed from inside the database: no cluster route (Twingate not running on the dev box). The speed improvement is not shown on production.
- id: 01MB5MDEC7FHRQ1FEJ5NZR20JP
  author: Steve Vine
  at: 2026-12-31T08:45:39.591735Z
  text: |-
    31 Dec, about 08:44 GMT: with Steve's go-ahead, both production database disks were changed from gp2 to gp3 in AWS (vol-034df8a63be7e6179, standby, then vol-031eb7bd05820097a, live). Limit now 3,000 reads/s and 125 MB/s, was 150 reads/s. No restarts; replication kept up (about 1 ms lag). At 08:45 AWS showed both as "optimizing", 0%.

    Before and after, one load each:
    - vulnerability-figures: 21.8 s at 07:46, 42.7 s at 08:41, 74 s at 08:39; 5.4 s at 08:44 after the change.
    - inventory/figures: 18.7 s at 07:46; after the change it loaded and did not appear in the slow-request log.
    - General queue: jobs finishing every second or two at 08:44.

    Not retested since the change: vulnerability-targets/summary (197 s) and vulnerabilities/coverage/agreement (193 s and 278 s). Those requests started before it.

    Still to do in the infra repo (Steve): the storage class says gp2, so a replacement disk would be gp2.
assignee: steve
label:
- bug
priority: high
task_status: review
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