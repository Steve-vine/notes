---
id: 01M8QAW3VCEZW3X814GHG7FV9N
created: 2026-11-30T22:58:08.876871Z
updated: 2026-12-01T00:26:59.291072Z
type: task
title: 'Security Feed ▸ Products: each row''s Confirm, Change/Choose and Not tracked/Undo sit in their own place, under a heading, lined up down the table'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2330
sprint: sx39tkg
comments:
- id: 01M8QC3FQMS3D8ATNX8TNDG6FE
  author: Steve Vine
  at: 2026-11-30T23:19:38.996125Z
  text: |-
    Built: PR #2337, on auto-merge (screen only).

    What people now see:
    - The buttons sit under a column headed "Actions".
    - Each kind of button has a fixed place: Confirm, then Change or Choose, then Not tracked or Undo. A row without Confirm leaves that place empty, so the buttons line up down the table and under the heading.
    - On a narrow window the table scrolls sideways inside the tab, as the other registers do, instead of squeezing the buttons.
    - The status pill stays in Status; the buttons do what they did before.

    For you to decide: the screen conventions say row actions sit in a trailing, unlabelled column, and about 93 lists follow that. I kept that rule for everything else and added that where rows offer different buttons, the column is headed and each kind has a fixed place (Products being the example). If you'd rather every list headed its actions column, that's a sweep as a task of its own.
- id: 01M8QFYE0TCFBET48G49EDYCDE
  author: Steve Vine
  at: 2026-12-01T00:26:47.706695Z
  text: |-
    Pre-UAT: Passed (staging f301f597e, E2E Admin A).
    - The last column is headed ACTIONS. Measured on all 18 rows: Confirm always starts at the same place, Change/Choose at the next, Not tracked/Undo at the third, across Suggested, Confirmed, Not tracked and No match rows; a row without Confirm leaves its place empty.
    - At a 900 px window the table scrolls sideways inside its frame (the page doesn't), and every button stays on one line.
    No data changed.
    Screenshots: ~/compass-uat/sprint-135/COM-2330/
assignee: steve
label:
- bug
priority: medium
task_status: review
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