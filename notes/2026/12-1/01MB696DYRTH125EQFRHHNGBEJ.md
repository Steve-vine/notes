---
id: 01MB696DYRTH125EQFRHHNGBEJ
created: 2026-12-31T14:48:49.880761Z
updated: 2026-12-31T14:48:49.880761Z
type: task
title: 'Inventory ▸ Technology: the Location column doesn''t wrap'
assignee: steve
label: improvement
task_status: backlog
priority: low
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2791
---
**Steve, 31 Dec 2026 (testing production, Technology assets):** "The Location column is currently wrapping, can you make that non-wrapping."

## What's wrong
In `InventoryPage.tsx`, `TECH_COLUMNS`' `location` column has `wrap: true` and a width of 170, so a longer location runs onto a second line and makes the row taller.

## Fix
- Location stays on one line, like the other columns. The column widens to fit it; the text is never cut short.
- Check what `LocationCell` draws inside it too: nothing in it should wrap or stack.
- Name keeps wrapping, as now.

## Done when
- No row on Technology is taller because of its Location, with the longest location on production.
- The full location is readable, and the table scrolls sideways if the window is too narrow.

Independent: frontend only. Goes well with COM-2788 (the Sources column), which frees up width. Not in a sprint yet (backlog, Steve).