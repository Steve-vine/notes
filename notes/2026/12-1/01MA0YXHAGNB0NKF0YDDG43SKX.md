---
id: 01MA0YXHAGNB0NKF0YDDG43SKX
created: 2026-12-17T02:57:18.672587Z
updated: 2026-12-17T03:22:24.46648Z
type: task
title: Inventory Overview's "Not checked yet" line names servers and devices apart, so devices whose source lists no patches don't read as servers Compass can't check
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2592
sprint: szastez
comments:
- id: 01MA0ZQZ3B5ZTD7X95HTXMN6G3
  author: Steve Vine
  at: 2026-12-17T03:11:44.747325Z
  text: |-
    Done — merged in PR #2582 (e74cd8bfe). Front end only, no migration and no API change.

    Inventory ▸ Overview ▸ Patching against targets now names what's left out separately, and only within the chosen Servers / Devices / All: "Not checked yet: 1 server Compass can't yet check for missing fixes · 10 devices whose source lists no patches, left out of the figures."
    - "10 devices" opens Devices filtered to Patch status Not known.
    - With nothing left out, it reads "Not checked yet: none."

    Checks: targets.test.ts and OverviewTab.test.tsx updated (Servers alone; All with both parts and the devices link), with 11 passing; tsc, eslint and prettier are clean. CI was green before the merge.
- id: 01MA10BFTJK6GTGANSA8XMQ1HR
  author: Steve Vine
  at: 2026-12-17T03:22:24.466109Z
  text: |-
    Pre-UAT (staging e74cd8bfe, 17 Dec, E2E Test Company, E2E Admin A): **Passed**.

    - **Inventory ▸ Overview ▸ Patching against targets, under All:** "Not checked yet: 10 devices whose source lists no patches, left out of the figures." There's no server part, because all 3 servers are checked. "10 devices" opens /inventory?tab=devices&dpatching=not_known. ✔
    - **Under Servers:** "Not checked yet: none." ✔

    Screenshot: ~/compass-uat/sprint-141/COM-2592/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in the sprint 141 pre-UAT of **COM-2587** and **COM-2588** (staging fffb4e7a8, 17 Dec, E2E Test Company).

## What's wrong
Inventory ▸ Overview ▸ Patching against targets says "Not checked yet: 10 machines Compass can't yet check for missing fixes", under All. All 3 of E2E's servers are checked (Polaris says so too). The 10 are workstations whose patch source lists no patches (Device gaps ▸ Patch status: 10 not known). Sharing COM-2588's "Not checked yet" name makes them read as servers Compass can't judge.

## After the fix
- The line names each part, and only parts in the chosen Servers / Devices / All:
  - "Not checked yet: 1 server Compass can't yet check for missing fixes · 10 devices whose source lists no patches, left out of the figures."
- "10 devices" opens Devices filtered to Patch status Not known.
- With nothing on either side it says "Not checked yet: none."

## Done when
- [ ] On staging, E2E Test Company's line under All reads "… 10 devices whose source lists no patches …", with no server part, and the link opens those 10.
- [ ] Under Servers there's no device part.

## Notes
Front end only, independent: `inventory/targets.ts` `leftOut` and `inventory/TargetsPanel.tsx`. The API already sends `servers.not_checked` and `devices.not_checked` apart.