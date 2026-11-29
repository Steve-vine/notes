---
id: 01M8M7FCJ1C1VNEP0RJWD78VJP
created: 2026-11-29T18:01:02.785021Z
updated: 2026-11-29T18:01:05.808986Z
type: task
title: The Browser smoke's "every screen opens" walk is split by menu group, so a big account's walk can't outgrow its time limit
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2289
sprint: stm49ky
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (test suite only). Follows COM-2258. Found by the staging deploy of 5d9439397 (29 Nov 2026).

## What's wrong
"every screen opens for admin a" walks every screen and tab of Admin A's menu as one test. As screens are added (sprint 133's this week), it took over 6 minutes and hit the per-test limit ("Test timeout of 360000ms exceeded"): the deploy went red with nothing broken. With two browsers, that one long test is also the floor on how long the checks take.

## What changes
- Each account's walk is split by menu group (one test per group, per account), so no single test grows with the whole menu and the two browsers share the work evenly.
- Same screens and tabs checked; red still means a screen broke.

**Done when:** the next staging deploys' Browser smoke is green inside the deploy, with Admin A's walk in several tests each well under the limit.