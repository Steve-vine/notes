---
id: 01MB9D6WVB3AEPR4XRJCDBQRNY
created: 2027-01-01T19:56:42.731476Z
updated: 2027-01-01T20:47:41.072887Z
type: task
title: 'Inventory ▸ Devices: a long "Same device as…?" pill no longer stretches the Name column'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2839
sprint: svc4rgm
comments:
- id: 01MB9DYF2X0B3EQEVSTJYGPGDT
  author: Steve Vine
  at: 2027-01-01T20:09:35.069375Z
  text: Merged to main (#2811). The pill wraps, so the Name column is 220 px on staging's data instead of 1,126, and every other column shows. It also corrects COM-2821's change-log line. Going to staging now.
- id: 01MB9G47GGQHPWCVHNR9FV13FD
  author: Steve Vine
  at: 2027-01-01T20:47:41.072726Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. The Name column is 220 px and the pill''s whole text reads over several lines. Screenshot: ~/compass-uat/sprint-147/COM-2839/.'
assignee: steve
label:
- bug
priority: low
task_status: review
---
Found in the pre-UAT pass of sprint 147, 1 Jan 2027, on staging. Already so in v0.73.0. Independent.

One device's "Same device as … (from …, …, …)?" pill made the Name column 1,126 px wide, pushing every other column off the window. The pill's text now wraps, at a width that keeps the column readable.

Also in this PR: COM-2821's change-log line said every number on Inventory ▸ Overview opens a list with exactly that many rows. Numbers of patches open the servers or devices missing them, so the line now says so.

## Done when
- With such a pill, the Name column stays near the width of the names, and the pill's whole text can be read.