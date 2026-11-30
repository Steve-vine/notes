---
id: 01M8PARVCKHGQNHN0W7J8R1R1Q
created: 2026-11-30T13:37:07.4751Z
updated: 2026-11-30T13:37:07.4751Z
type: task
title: The workflow Add picker has a line between the pinned blocks and Find a block, as the Compass menu does (and the New request picker the same)
priority: medium
label: bug
assignee: steve
task_status: todo
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2316
---
**Independent** (screen only). Steve, 30 Nov: in the workflow builder's Add picker (+ Add / A), the pinned blocks run straight into **Find a block**, with no line between them. The Compass menu has a thin line there.

## What people see
- With pinned blocks, there's a thin line between the row of pins and **Find a block**: the same line, colour and spacing as the Compass menu draws between its pinned pages and **Find a page**.
- With no pins, Find sits at the top of the picker as now, with no line above it.
- The **New request** picker in Access Control (COM-2315) is built the same way, so it gets the line too if it ever shows a row above Find.
- The IA brief's *Choosing from a list* says a picker's pinned row is separated from Find by a line, so the next picker gets it without being asked.

**Done when:** on staging, as E2E Admin A, the workflow Add picker with pinned blocks shows the line between the pins and Find a block, matching the Compass menu side by side; with no pins it shows no line above Find; and COM-2315's picker is checked with the same rule.