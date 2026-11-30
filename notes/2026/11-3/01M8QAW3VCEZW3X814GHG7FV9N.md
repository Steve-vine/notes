---
id: 01M8QAW3VCEZW3X814GHG7FV9N
created: 2026-11-30T22:58:08.876871Z
updated: 2026-11-30T22:59:26.547655Z
type: task
title: 'Security Feed ▸ Products: each row''s Confirm, Change/Choose and Not tracked/Undo sit in their own place, under a heading, lined up down the table'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2330
sprint: sx39tkg
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (screen only). Steve, 30 Nov, while testing.

## What's wrong
On Security Feed ▸ Products, the buttons to the right of the Status column (Confirm, Change or Choose, Not tracked or Undo) sit in a column with no heading, packed against the right edge. Each row shows a different set (Confirm only on a suggestion; Not tracked or Undo depending on whether it's been decided), so the same button lands in a different place on every row and nothing lines up.

## What people see
- The buttons have a column of their own with a heading (e.g. **Actions**), the same as other lists with row actions.
- Each kind of button has a fixed place in that column, so it's in the same spot on every row: **Confirm** first, then **Change / Choose**, then **Not tracked / Undo**. A row without one (no Confirm once decided) leaves its place empty rather than shifting the others along.
- They line up with each other down the table and with the column's heading, at every window width; on a narrow window the column keeps its width and the table scrolls sideways as other lists do, rather than buttons wrapping.
- The Status pill stays in the Status column; nothing else changes about what the buttons do.
- If the IA brief's *Screen conventions* doesn't already say it: row actions sit in a headed column, each in a fixed place.

**Done when:** on staging, as E2E Admin A in E2E Test Company, on Security Feed ▸ Products with a mix of suggested, confirmed and not-tracked rows, every row's Confirm, Change/Choose and Not tracked/Undo line up in their own places under one heading, at a wide and a narrow window.