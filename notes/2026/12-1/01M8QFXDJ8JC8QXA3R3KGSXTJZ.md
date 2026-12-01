---
id: 01M8QFXDJ8JC8QXA3R3KGSXTJZ
created: 2026-12-01T00:26:14.472609Z
updated: 2026-12-01T00:26:18.435703Z
type: task
title: A Decision's words stay inside the diamond, top and bottom lines included, at every size
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2331
sprint: sx39tkg
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (screen only). Found in the pre-UAT pass of COM-2329, 1 Dec.

## What's wrong
On the flowchart canvas, a Decision with a three-line label (e.g. "Reconfiguration authorisation acknowledged?" at its default 200×80 or its smallest width, or "Did the backup finish overnight without any errors?") has the ends of its first and last lines touching or crossing the diamond's slanted edges, by up to about 2 px. Two-line labels are clear. The words get the middle half of the shape's width, but near its top and bottom points the diamond is narrower than that.

## What people see
- A Decision's words stay inside the diamond, clear of its edges, with the same margin as other shapes: every line, the first and last included, at the default size and down to the smallest.
- Where the words wouldn't fit at the shape's size, the shape grows taller (as it does now for more lines) or the lines wrap narrower near the points, rather than the words crossing the outline.
- The canvas, the document view and the PDF agree (COM-2329's measuring is unchanged).

**Done when:** on staging, as E2E Admin A, Decisions labelled "Reconfiguration authorisation acknowledged?" and "Did the backup finish overnight without any errors?" at their default size and their smallest width show every line inside the diamond when zoomed in, and a two-line label still looks as before.