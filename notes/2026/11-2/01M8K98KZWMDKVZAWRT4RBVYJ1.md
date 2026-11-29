---
id: 01M8K98KZWMDKVZAWRT4RBVYJ1
created: 2026-11-29T09:13:03.740636Z
updated: 2026-11-29T11:59:05.201599Z
type: task
title: The staging deploy's Browser smoke finishes within its time limit
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2258
sprint: stm49ky
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (CI only).

## What's wrong
Since sprint 132, the Browser smoke that runs inside each staging deploy hits its 15-minute step limit at 40 of 41 tests. Nothing fails, but every deploy shows red until the standalone Browser smoke is run, which passed 41 of 41 in 14.8 minutes on 28 Nov. "Every screen opens for…" takes 1.5 minutes per account and is most of the time.

## What changes
One of these, chosen in the task:
- the step's limit is raised with headroom, the deploy job's own limit to match; or
- the smoke is split into two parallel parts (journeys, and every screen per account); or
- "every screen opens" gets faster.

It stays the same set of checks, and red still means a screen or journey broke.

**Done when:** three staging deploys in a row show the Browser smoke green inside the deploy, with every test run.