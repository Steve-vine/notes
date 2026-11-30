---
id: 01M8PAGZ5QSCTQPVHSNDPJ8C1Y
created: 2026-11-30T13:32:49.207835Z
updated: 2026-11-30T20:14:17.074069Z
type: task
title: New request in Access Control opens the picker (JML, Groups, Exceptions), the same as Workflows' picker, and R opens it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2315
sprint: sx39tkg
comments:
- id: 01M8PP4J5V4C4SQPWE277MZKNK
  author: Steve Vine
  at: 2026-11-30T16:55:45.595126Z
  text: |-
    Built: PR #2333 (migration 0982_pinned_request_kinds), on the chain after COM-2319.

    What people now see:
    - New request (no arrow) opens a picker in the middle of the screen, with the cursor in "Find a request".
    - JML, Groups and Exceptions run down the left; each request is a tile with a one-line description. Choosing one opens the same form as before. A review's removals never appear.
    - Requests can be pinned along the top (numbered 1–8, the number keys open them), dragged into order and unpinned, with the line between the pins and Find. Pins are saved for the person and follow them to any browser.
    - R opens the picker on the Requests tab, but not while typing in a field. In Find, R is a letter. R closes it from the pins, groups or tiles; Esc or a click outside closes it from anywhere. The button's tooltip says "Raise a request (R)", as the builder's says "Add a block (A)".
    - Without the right to raise a request: no button, and R does nothing.

    The tile descriptions are new wording, so please check them:
    - Joiner: "Set up a new starter's account and access"
    - Mover: "Change someone's role, details and access when they move"
    - Leaver: "Disable a leaver's account and take away their access"
    - Group create: "Ask for a new security group, with an owner"
    - Group delete: "Ask for a security group to be deleted"
    - Membership change: "Add or remove someone's groups, mailboxes or roles outside their role"

    The workflow builder's Add picker and New request now share one picker, so both have the dark-mode glow (COM-2317) and the pins line (COM-2316). ADR 0152 amended.
- id: 01M8Q1G2FJ7CSQBDD7T84CWJQA
  author: Steve Vine
  at: 2026-11-30T20:14:17.073842Z
  text: |-
    Pre-UAT: Passed (staging ed8bc253f, E2E Test Company).
    - As E2E Admin A on Access Control ▸ Requests: New request (no arrow) opens a centred "New request" picker with the cursor in Find a request. JML (Joiner, Mover, Leaver), Groups (Group create, Group delete) and Exceptions (Membership change), each with its description.
    - Joiner opened the "New joiner(s)" form; cancelled, nothing submitted.
    - R opens the picker on the Requests tab; R in the "Find a reference or a name" box just types; R on the Role matrix tab does nothing; "r" types in Find; Esc closes.
    - Pinned Joiner and Group create: they show above Find as 1 and 2 with the line, and are still there after a reload. Unpinned them again.
    - E2E Viewer can't open Access Control at all, so there's no button and R does nothing there.
    - The workflow builder's Add picker (same picker) still works.
    Small thing noticed (not part of this task): with the picker open, Polaris's status bar reads "Access Control ▸ Requests · Requests · Requests · New request".
    Screenshots: ~/compass-uat/sprint-135/COM-2315/
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**On the chain** (pinned requests are saved per person, as pinned blocks are: a migration and an API change). Steve, 30 Nov: use the new picker for Requests in Access Control, the same as Workflows (ADR 0152 amendment, IA brief *Choosing from a list*; kit `PickerTile`/`PickerGrid`, as the workflow builder's block picker uses, pinned blocks COM-2290).

## What's there now
**New request** on the Requests tab opens a small dropdown listing six kinds of request: Joiner, Mover, Leaver, Group create, Group delete, Membership change.

## What people see
- **New request** (no dropdown arrow) opens the picker, centred, the same as the workflow builder's Add picker: a **Find** box with the cursor in it, the groups on the left and the request tiles beside them.
- Three groups, in this order:
  - **JML**: Joiner, Mover, Leaver
  - **Groups**: Group create, Group delete
  - **Exceptions**: Membership change
- Each tile has the request's name and a one-line description of what it does. Choosing one opens the same request window it opens today. Nothing about raising a request changes after that.
- **Pinned requests**, as with pinned blocks: a pin on each tile pins it to a row along the top of the picker, above Find, with a line between them (COM-2316). Pins can be dragged into order and unpinned. They're saved for the person and follow them to any browser. With nothing pinned there's no row.
- **R opens the picker** while on the Requests tab, for anyone who can see New request. In the picker's Find box every letter types, R included. R closes the picker only from the pins, groups or tiles, and Esc or a click outside closes it from anywhere (the same rules as A in the builder and M in the menu, COM-2303/2304).
- Anyone who can't raise a request still sees no button, and R does nothing.
- Recertification removals stay out of the picker: Compass raises those itself.

**Done when:** on staging, as E2E Admin A in E2E Test Company, New request and R both open the picker with JML, Groups and Exceptions holding the six requests; typing "r" in Find searches without closing it; each tile opens its request window; pinning two requests puts them on the top row above the line, and they are still there after a reload; and the Browser smoke crawl still walks New request.