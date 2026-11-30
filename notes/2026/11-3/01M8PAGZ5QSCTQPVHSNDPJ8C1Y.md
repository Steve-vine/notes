---
id: 01M8PAGZ5QSCTQPVHSNDPJ8C1Y
created: 2026-11-30T13:32:49.207835Z
updated: 2026-11-30T13:32:50.901797Z
type: task
title: New request in Access Control opens the picker (JML, Groups, Exceptions), the same as Workflows' picker, and R opens it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2315
sprint: sx39tkg
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Independent** (screen only). Steve, 30 Nov: use the new picker for Requests in Access Control, the same as Workflows (ADR 0152 amendment, IA brief *Choosing from a list*; kit `PickerTile`/`PickerGrid`, as the workflow builder's block picker uses).

## What's there now
**New request** on the Requests tab opens a small dropdown listing six kinds of request: Joiner, Mover, Leaver, Group create, Group delete, Membership change.

## What people see
- **New request** (no dropdown arrow) opens the picker, centred, the same as the workflow builder's block picker: a **Find** box at the top with the cursor in it, the groups on the left and the request tiles beside them.
- Three groups, in this order:
  - **JML**: Joiner, Mover, Leaver
  - **Groups**: Group create, Group delete
  - **Exceptions**: Membership change
- Each tile has the request's name and a one-line description of what it does. Choosing one opens the same request window it opens today. Nothing about raising a request changes after that.
- **R opens the picker** while on the Requests tab, for anyone who can see New request. In the picker's Find box every letter types, R included. R closes the picker only from the groups or tiles, and Esc or a click outside closes it from anywhere (the same rules as A in the builder and M in the menu, COM-2303/2304).
- Anyone who can't raise a request still sees no button, and R does nothing.
- Recertification removals stay out of the picker: Compass raises those itself.

**Done when:** on staging, as E2E Admin A in E2E Test Company, New request and R both open the picker with JML, Groups and Exceptions holding the six requests; typing "r" in Find searches without closing it; each tile opens its request window; and the Browser smoke crawl still walks New request.