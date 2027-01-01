---
id: 01MB9E36N5NYVXH3KKHC1AXCAF
created: 2027-01-01T20:12:10.277276Z
updated: 2027-01-01T20:47:40.603294Z
type: task
title: 'Browser smoke: the Discovered tab''s count includes what waits in Products'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2840
sprint: svc4rgm
comments:
- id: 01MB9G471VHF6PY60PXZJCGCNV
  author: Steve Vine
  at: 2027-01-01T20:47:40.603165Z
  text: Merged (#2812). The full Browser smoke is green on staging (c7031be3c, 1 Jan).
assignee: steve
label:
- bug
priority: high
task_status: review
---
The Browser smoke on staging (1 Jan 2027, e98972ed9) failed 1 of 44: it still expects the Discovered tab to count resources only. COM-2807 made it count what waits in Products too ("48: 2 resources awaiting a decision, 46 to sort out in Products"). The app is right; the check is out of date.

## Done when
- The smoke accepts either part or both, and checks the tab's number is their sum.
- It also opens the two new Products views, Accepted and Rules.
- The Browser smoke is green on staging.