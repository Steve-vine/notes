---
id: 01M8PARVCKHGQNHN0W7J8R1R1Q
created: 2026-11-30T13:37:07.4751Z
updated: 2026-11-30T16:55:40.596272Z
type: task
title: The workflow Add picker has a line between the pinned blocks and Find a block, as the Compass menu does; the New request picker the same
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2316
sprint: sx39tkg
comments:
- id: 01M8PP4D9MKPRF5N7NSRNZASW3
  author: Steve Vine
  at: 2026-11-30T16:55:40.596026Z
  text: |-
    Built: PR #2327, merged to main (c2ae27bec).

    What people now see: in the workflow builder's Add picker, with blocks pinned, a thin line sits between the pinned row and "Find a block": the same line, colour and spacing as the Compass menu. With nothing pinned there's no line above Find, as before. The New request picker (COM-2315) shares the same picker, so it has the line too. The IA brief's "Choosing from a list" now says a picker's pinned row is separated from Find by a line.
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (screen only). Steve, 30 Nov: in the workflow builder's Add picker (+ Add / A), the pinned blocks run straight into **Find a block**, with no line between them. The Compass menu has a thin line there.

## What people see
- With pinned blocks, there's a thin line between the row of pins and **Find a block**: the same line, colour and spacing as the Compass menu draws between its pinned pages and **Find a page**.
- With no pins, Find sits at the top of the picker as now, with no line above it.
- The **New request** picker in Access Control (COM-2315, which has pinned requests too) shows the same line between its pins and **Find**.
- The IA brief's *Choosing from a list* says a picker's pinned row is separated from Find by a line, so the next picker gets it without being asked.

**Done when:** on staging, as E2E Admin A, the workflow Add picker with pinned blocks shows the line between the pins and Find a block, matching the Compass menu side by side; with no pins it shows no line above Find; and the New request picker (COM-2315) follows the same rule. Built after COM-2315 if that lands first, otherwise COM-2315 picks it up.