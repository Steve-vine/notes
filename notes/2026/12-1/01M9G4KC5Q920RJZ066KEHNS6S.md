---
id: 01M9G4KC5Q920RJZ066KEHNS6S
created: 2026-12-10T14:09:31.831934Z
updated: 2026-12-10T14:46:27.38486Z
type: task
title: 'Inventory: the Devices tab shows a count like the other tabs and lines up with them'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2508
sprint: sb9n123
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Seen by Steve on production (v0.40.0), 10 Dec.** In Inventory, Technology assets, Data assets, Software and Discovered each show a count next to their name. The **Devices** tab (COM-2494) shows none, and its label doesn't line up with the others.

Cause: `InventoryPage.tsx` builds the tab list with `{ value: 'devices', label: 'Devices' }` and no `count`, while the other tabs take theirs from `useInventoryCounts`. A tab with no count renders without the pill, so it sits out of line.

**Done when**
1. The Devices tab shows a count, the same way the others do (the same pill, placeholder while loading). The count is the size of the Devices list as the tab first opens: the company's devices, under the tab's default filter. The number on the tab matches the list's result count.
2. The count comes from the server with the other tab counts (`useInventoryCounts`, or the devices endpoint's total), not from loading the whole list.
3. All Inventory tabs line up, on desktop and phone, with and without Settings.
4. A test fails if any Inventory tab is built without a count (the same guard covers a future tab), plus a test that Devices' count matches its list.

Independent (the count may add a field to the Inventory counts response; if so it's an API change: generated types regenerated, on the chain).