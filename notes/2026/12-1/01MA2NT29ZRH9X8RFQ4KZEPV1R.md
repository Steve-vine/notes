---
id: 01MA2NT29ZRH9X8RFQ4KZEPV1R
created: 2026-12-17T18:56:36.671177Z
updated: 2026-12-17T20:11:05.870054Z
type: task
title: Access Control's lists pan sideways on a phone when a name is one long word
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2606
sprint: s7jttha
comments:
- id: 01MA2Q8FSV5ERX5HAWB213FCPD
  author: Steve Vine
  at: 2026-12-17T19:21:57.819567Z
  text: |-
    Built and merged: PR #2593.

    - On a phone, a long name with no spaces now breaks onto a new line in every Access Control list, including Role matrix's owner and group chips.
    - Measured at phone width with long names in every list: 10 of the 12 lists slid sideways before, none does now.
    - Nothing changes on a desktop.

    Not on staging yet: it goes with COM-2605.
- id: 01MA2T2EREW3VBZZN2T7E05N3S
  author: Steve Vine
  at: 2026-12-17T20:11:05.869872Z
  text: |-
    Pre-UAT on staging (fc30462ec), 17 Dec, as E2E Admin A, at phone width (375px).

    PASSED: nothing slides sideways on Role matrix, Requests, the Unrequested, Adopted and Recorded lists, Coverage, Reports, or Conditional Access's two lists. Coverage was 15px too wide before.

    NOTHING TO SEE: Expedited changes and Recertification showed no rows in E2E Test Company. Both were measured locally with long names, and fit.

    Screenshots: ~/compass-uat/sprint-142/COM-2606/
assignee: steve
label:
- bug
priority: low
task_status: review
---
Found in Claude's pre-UAT pass of COM-2596 on staging, 17 Dec 2026.

## What's wrong
On a phone, Access Control ▸ Coverage is 15px wider than the screen. A group called `Twingate.Application.Chinwag.AI.Voice.Agent.Portal.UK` has no spaces, so it can't wrap. Any of the tab's lists does the same with a name like that.

## Done when
- [ ] On a phone, a long name breaks onto a new line and no Access Control list pans sideways: Role matrix, Requests, Validation, Recertification, Coverage, Reports, Conditional Access.
- [ ] Nothing changes on a desktop.