---
id: 01MB696DYRTH125EQFRHHNGBEJ
created: 2026-12-31T14:48:49.880761Z
updated: 2026-12-31T15:04:54.739112Z
type: task
title: 'Inventory ▸ Technology: Location, Make, Model, Serial number and Info don''t wrap'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2791
assignee: steve
label:
- improvement
priority: low
task_status: backlog
---
**Steve, 31 Dec 2026 (testing production, Technology assets):** "The Location column is currently wrapping, can you make that non-wrapping." Then: "Check for any other wrapping columns."

## What's wrong
In `InventoryPage.tsx`, six of `TECH_COLUMNS` have `wrap: true`, so their cells can run onto a second line and make the row taller: Name, Location, Make, Model, Serial number and Info. Info's pills also wrap by themselves (`InfoPills` in `AssetInfo.tsx`, `Group wrap="wrap"`). The other columns stay on one line (checked in code, 31 Dec).

## Fix
- **Location, Make, Model, Serial number and Info stay on one line.** Each column widens to fit; nothing is cut short.
- Info's pills sit side by side. Check where else `InfoPills` is used before changing it there.
- **Name keeps wrapping** (told to Steve): it's the longest, and carries the search note and "Needs completing".

## Done when
- With every column ticked, no row on Technology is taller because of any column but Name, using production's longest values.
- Every value is readable in full, and the table scrolls sideways if the window is too narrow.

Independent: frontend only. Goes well with COM-2788 (the Sources column), which frees up width. Not in a sprint yet (backlog, Steve).