---
id: 01MB5QYB1V385RWEVH6MZ7XAM6
created: 2026-12-31T09:47:18.971129Z
updated: 2026-12-31T12:46:21.870445Z
type: task
title: Linux fix look-ups use COM-2774's new index on real data
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2776
sprint: st5307n
comments:
- id: 01MB5TYXQ4AMXE7RKDEBAHQ756
  author: Steve Vine
  at: 2026-12-31T10:40:03.812211Z
  text: |-
    PR #2755, merged as 9d3f3fad6. No migration, no API change.

    **What changed from the plan:** the disk setting alone wasn't enough on production's larger table. Given a server's package names, the database expected 228,000 matching rows where about 13,000 match. The names are now passed in a way that avoids that wrong estimate, and the disk setting applies to these look-ups only.

    **Pre-UAT: Passed on staging** (staging-20261231-1019, 31 Dec)

    - Ran the deployed look-up, read-only, on 11 of staging's 12 Linux servers: no whole-table reads, and exactly the same fixes as the old look-up on every one. A time limit stopped the run before the twelfth.
    - The whole-table count stayed at 416 from the deploy at 10:21 until that comparison, while index reads rose by over 13,000. It then rose to 426 during the comparison, which ran the old look-up on purpose, and stayed there to 10:40.
    - Browser check green: 13 journeys, 44 screens.

    **Not checked**

    - "Read now" on the E2E test servers: both have been waiting to be accepted again since 30 Dec.
    - Production, until a release. Its standby, which doesn't have the new index yet, does choose the existing package index with the new query.

    **Seen along the way:** checking a server with about 660 packages still takes about 5 seconds, none of it whole-table reads.
- id: 01MB62665E218FS1XTQXFX0QAF
  author: Steve Vine
  at: 2026-12-31T12:46:21.870274Z
  text: |-
    **On production, 0.72.0 (31 Dec): working.** Covers COM-2774 too.

    - The new index is built (54 MB). With a real server's packages, the database uses both indexes.
    - Whole-table reads stayed at 529,859 from 12:22 to 12:45. In that time a company-wide Security Feed match (4,975 matches) and an exact-match job both finished.
    - Checking Linux servers took 118 and 133 seconds, against 151 to 165 seconds after the disk change and 219 seconds in one run after the cache change. Overnight it was 2 to 45 minutes.
    - The exact-match job varies: 387, 426 and 818 seconds, against 913 seconds in one run after the cache change. No clear gain can be claimed there yet.

    The disks (gp3, 08:44) and the database cache (1 GB, about 09:26) also changed this morning, so the times aren't down to this fix alone.
assignee: steve
label:
- bug
priority: high
task_status: review
---
## Why

Found in the pre-UAT check of COM-2774 on staging, 31 Dec. The index is built, but on real data the database still chooses to read the whole table. It assumes slow spinning disks, so the index looks marginally dearer (36.0k against 35.9k). The synthetic data used for COM-2774 didn't show this.

## Fix

Tell the database these look-ups run on solid-state storage (`random_page_cost` 1.1), for these look-ups only.

## Measured on staging (one real server's packages, read-only)

- Pages read: 32,600 before, 7,600 after.
- Time with the data in memory: 4.6 s before, 0.14 s after.
- The same 13,107 fixes found either way.

## Done when

- The look-ups on staging use the index without being told to by hand, and find the same fixes.
- The count of whole-table reads on staging stops climbing with them.