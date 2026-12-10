---
id: 01M9G4KC5Q920RJZ066KEHNS6S
created: 2026-12-10T14:09:31.831934Z
updated: 2026-12-10T16:24:57.6013Z
type: task
title: 'Inventory: the Devices tab shows a count like the other tabs and lines up with them'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2508
sprint: sb9n123
comments:
- id: 01M9GCBA2GTSYZ0ZPVYJVTSPH3
  author: Steve Vine
  at: 2026-12-10T16:24:56.144677Z
  text: |-
    Pre-UAT on staging 2d51ac475 (merged as #2501), E2E Test Company, E2E Admin A, 10 Dec 16:17 GMT. Points 1, 2 and 4 PASSED; point 3 FAILED by half a pixel, fixed forward in COM-2513 (PR #2505).

    1. Devices shows its count in the same pill as the others: "Devices 1568". The list it opens on (Workstations, not gone) reads "1,568 devices", so they match. While loading it shows the same "…" placeholder as the other counts (covered by the inventoryTabs tests).
    2. The count comes from the server with the other Inventory counts (a new "devices" number), not from loading the list.
    3. Lining up:
       - Phone (390 px): "Devices 1568" and "More 5" sit level. PASSED.
       - Desktop: the five counted tabs (Technology assets, Devices, Data assets, Software assets, Discovered) all start at the same pixel. Settings, the one tab without a count, still sits 0.5 px lower (129.50 against 129.00). That is one device pixel on a Retina screen. FAILED. Before this task the gap was 1 px, and Devices was off too.
       - The cause is that the pill's smaller text on the label's baseline makes a counted label's line 19 px tall against Settings' 18 px. Hanging the pill from the top of the line fixed it live on staging (every tab at 129.00, pills still centred). That fix is COM-2513, PR #2505, auto-merge on.
    4. Tests: a tab built without a count fails a test (inventoryTabs, with the same guard for any future tab), and a test checks that Devices' count matches its list.

    Screenshots: ~/compass-uat/sb9n123/COM-2508/ (before.png, desktop-tabs.png, phone-tabs.png).
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Seen by Steve on production (v0.40.0), 10 Dec.** In Inventory, Technology assets, Data assets, Software and Discovered each show a count next to their name. The **Devices** tab (COM-2494) shows none, and its label doesn't line up with the others.

Cause: `InventoryPage.tsx` builds the tab list with `{ value: 'devices', label: 'Devices' }` and no `count`, while the other tabs take theirs from `useInventoryCounts`. A tab with no count renders without the pill, so it sits out of line.

**Done when**
1. The Devices tab shows a count, the same way the others do (the same pill, placeholder while loading). The count is the size of the Devices list as the tab first opens: the company's devices, under the tab's default filter. The number on the tab matches the list's result count.
2. The count comes from the server with the other tab counts (`useInventoryCounts`, or the devices endpoint's total), not from loading the whole list.
3. All Inventory tabs line up, on desktop and phone, with and without Settings.
4. A test fails if any Inventory tab is built without a count (the same guard covers a future tab), plus a test that Devices' count matches its list.

Independent (the count may add a field to the Inventory counts response; if so it's an API change: generated types regenerated, on the chain).