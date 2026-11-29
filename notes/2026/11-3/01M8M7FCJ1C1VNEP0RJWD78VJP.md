---
id: 01M8M7FCJ1C1VNEP0RJWD78VJP
created: 2026-11-29T18:01:02.785021Z
updated: 2026-11-29T18:41:49.561611Z
type: task
title: The Browser smoke's "every screen opens" walk is split by menu group, so a big account's walk can't outgrow its time limit
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2289
sprint: stm49ky
comments:
- id: 01M8M9T16RP7BG94GBGTMTJ6VA
  author: Steve Vine
  at: 2026-11-29T18:41:48.760201Z
  text: |-
    Built and merged: PR #2292 (main e838ebd20). Test suite only.

    Each account's "every screen opens" walk is now three tests, each taking every third menu entry (interleaved, so each gets a share of every group); the home screen is checked by the first, and a deeper page (a control, Evidence Collection and its review/check/workflows, the Library, a register, Integrations) by whichever slice reaches its menu entry, under the same "only if the menu offers it" rules. Same screens and tabs; red still means a screen broke. Checks tests 28 → 42.

    Checked: standalone run on the branch — journeys 13/13 (2.3 min), checks 42/42 (8.2 min), Admin A's slices 2.5, 1.4 and 2.0 min. Staging deploy e838ebd20 (18:30): **Passed**, green inside the deploy — journeys 13/13 in 2.0 min, checks 42/42 in 8.7 min.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (test suite only). Follows COM-2258. Found by the staging deploy of 5d9439397 (29 Nov 2026).

## What's wrong
"every screen opens for admin a" walks every screen and tab of Admin A's menu as one test. As screens are added (sprint 133's this week), it took over 6 minutes and hit the per-test limit ("Test timeout of 360000ms exceeded"): the deploy went red with nothing broken. With two browsers, that one long test is also the floor on how long the checks take.

## What changes
- Each account's walk is split by menu group (one test per group, per account), so no single test grows with the whole menu and the two browsers share the work evenly.
- Same screens and tabs checked; red still means a screen broke.

**Done when:** the next staging deploys' Browser smoke is green inside the deploy, with Admin A's walk in several tests each well under the limit.