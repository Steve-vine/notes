---
id: 01MA03BMKKZR5PB784N83YY6GF
created: 2026-12-16T18:55:43.281648Z
updated: 2026-12-17T01:04:45.416063Z
type: task
title: Twingate connectors - patching
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2583
sprint: szastez
comments:
- id: 01MA0RFA1RFSQ499HV3KDCHE1G
  author: Steve Vine
  at: 2026-12-17T01:04:41.016515Z
  text: |-
    Done — fixed by COM-2584, merged in PR #2578 (4cc9a9b37).

    The Patching tab this screenshot showed (per-server "Up to date" lines beside "missing 12 security fixes", and machines left out silently) is replaced by one list of the fixes missing across the asset's machines, with an Overdue view from the fix-by targets, and a line saying which machines can't be checked and why. See COM-2584 for what to look at.
assignee: steve
label: null
priority: medium
task_status: review
---
![CleanShot 2026-12-16 at 18.55.02.png](attachments/2026/12/01MA03BMKKZR5PB784N83YY6GF/CleanShot-2026-12-16-at-18.55.02.png)
