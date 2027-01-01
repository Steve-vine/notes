---
id: 01MB8JGSK7GCW1NGAYF7R4THYB
created: 2027-01-01T12:10:15.527493Z
updated: 2027-01-01T12:10:39.152962Z
type: task
title: 'Vulnerabilities ▸ Coverage: Workstations counts workstations only, not phones, tablets and printers'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2822
sprint: svc4rgm
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent.

## What's wrong
Workstations reads 1,809 with 685 not assessed (62% covered). The link opens 1,267 devices. The other 542 are phones, tablets, printers and the like, which nothing is expected to assess. For the 1,267 workstations, 143 aren't assessed: about 89% covered.

## Cause
`core/vulnerabilities/coverage.py` leaves out servers only.

## Fix
Count the same devices the link opens: kind Workstation. Don't add a row for the others unless Steve asks.

## Done when
- The figure equals the number of rows its link opens, and the percentage follows.
- Past points on any coverage graph: say in the PR whether they can be corrected.