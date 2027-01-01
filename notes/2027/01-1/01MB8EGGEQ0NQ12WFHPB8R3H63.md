---
id: 01MB8EGGEQ0NQ12WFHPB8R3H63
created: 2027-01-01T11:00:11.863197Z
updated: 2027-01-01T20:04:11.449133Z
type: task
title: 'Inventory ▸ Technology assets: show the Serial number column by default'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2805
sprint: svc4rgm
comments:
- id: 01MB91JRVH42QXV3G43MA4MYM7
  author: Steve Vine
  at: 2027-01-01T16:33:28.945754Z
  text: |-
    Built and merged (PR #2788), for staging with the rest of sprint 147.

    Technology assets shows Serial number from the start, for anyone who hasn't chosen their own columns. Saved choices are unchanged.

    Checked: 117 Inventory screen tests passed, full suite green.
- id: 01MB91NJFDP5QHRJSXMV2MV5Z8
  author: Steve Vine
  at: 2027-01-01T16:35:00.71718Z
  text: 'Correction to the comment above: people who have saved their own columns get Serial number too, as the task asks, and keep everything else they chose. They can hide it from then on.'
- id: 01MB9DMK1SWGPW00YZAYKP0FE7
  author: Steve Vine
  at: 2027-01-01T20:04:11.448971Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. Serial number shows in the Standard columns. The test assets have none recorded, so check a physical asset on production.'
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "Show serial number on technology assets".

## Today
The column exists but is hidden until ticked in Columns (COM-1757). Devices shows its own by default.

## Fix
1. Serial number is shown to everyone by default, and can still be hidden. Form, Make and Model stay hidden until ticked.
2. It fills in only for physical assets, as now: a virtual machine, container or application is an empty cell.
3. Anyone with saved column choices gets it too, unless they hide it from then on.

## Done when
- Someone who has never touched Columns sees it, and so does someone who has saved other choices.
- "Standard" in the Columns picker includes it.

Independent: screen only. Not started: waiting for Steve.