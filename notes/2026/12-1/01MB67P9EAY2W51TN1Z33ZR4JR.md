---
id: 01MB67P9EAY2W51TN1Z33ZR4JR
created: 2026-12-31T14:22:32.394419Z
updated: 2026-12-31T15:58:12.816363Z
type: task
title: 'Inventory ▸ Overview: Overdue patches'' "on x devices" leaves out a device whose Patch status says something else'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2789
sprint: svc4rgm
comments:
- id: 01MB6D5CXEF25156XGBN4WZ1T1
  author: Steve Vine
  at: 2026-12-31T15:58:10.350129Z
  text: |-
    Merged (#2763) and on staging 19133ea74. Pre-UAT, 31 Dec, E2E Test Company: Passed.
    - Overdue patches says "3 on 3 devices" and opens three devices, with "Any overdue patch" shown in the filter.
    - Patching SLA by month now has the same 14-pixel gap above it as the other panels.
    Screenshots: ~/compass-uat/sprint-147/COM-2789/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found 31 Dec 2026 on staging, checking COM-2782 and COM-2783 in E2E Test Company.

Overdue patches says "3 on 2 devices" and opens E2E-LT-18 and E2E-LT-20. Its three patches are on three devices: Patching against targets' Critical row opens the third, E2E-LT-06.

The patches are counted from each device's list, but the devices by Patch status reading Patches overdue. A device whose status says something else first isn't counted, though its overdue patch is.

## Fix
1. "on x devices" counts the devices with an overdue patch, by the same rule as the patches.
2. It opens exactly those: Devices' Missing patches filter gains **Any overdue patch**.
3. Patch status itself doesn't change.

## Done when
- In E2E Test Company the tile says 3 on 3 devices and opens LT-06, LT-18 and LT-20.
- A device with an overdue patch whose Patch status is something else is counted and listed.