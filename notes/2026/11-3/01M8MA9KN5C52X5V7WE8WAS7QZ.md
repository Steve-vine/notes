---
id: 01M8MA9KN5C52X5V7WE8WAS7QZ
created: 2026-11-29T18:50:19.173337Z
updated: 2026-11-29T21:19:24.405064Z
type: task
title: 'Choose where a new block joins: selecting a box also highlights one of its connection points (Yes or Otherwise), clicking the other moves it, and the next block added joins the highlighted one'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2292
sprint: sx39tkg
blocked_by:
- 01M8M4NNYGH94ZX2VM4YNDBVMQ
comments:
- id: 01M8MEQF2YYV2AQ84WZNP02DCW
  author: Steve Vine
  at: 2026-11-29T20:07:47.550081Z
  text: |-
    Built: PR #2299, merged to main (d8f512f68). It goes to staging with the sprint's deploy.

    What people now see:
    - Selecting a box fills one of its connection points in the selection colour and bolds its label (Yes or Otherwise). It starts on the first free one. A trigger or an action has only one point.
    - Clicking another free point moves the highlight there. Clicking a point on an unselected box selects that box with that point. Dragging from a point still draws a line.
    - The next block added (from + Add or A) joins the highlighted point. The new block is then selected with its own first free point highlighted, so a path builds downward.
    - A point that already has a line can't be chosen; its hover says "Yes: already joined to …". A box with no free point takes the next block just below it, unjoined.
    - The picker's top line says where the block goes: "Joins after <box> ▸ Otherwise", or "Not joined to anything".

    Differs from the task: there are no ←/→ keys for moving the highlight. On the canvas the arrow keys already move the selected box, so the highlight moves with a click only.
- id: 01M8MJTK7NED5648KP5QQE0TNX
  author: Steve Vine
  at: 2026-11-29T21:19:24.404844Z
  text: |-
    Pre-UAT: Passed (staging cca5f016d, E2E Admin A, E2E Test Company, 29 Nov).

    Steps and what I saw:
    1. On a new unsaved workflow, adding The evidence's status selected the condition with Yes highlighted.
    2. Clicking Otherwise's point moved the highlight to Otherwise.
    3. The picker's top line read "Joins after If the evidence's status is ▸ Otherwise".
    4. Adding a block (pinned 2, Set this evidence's status) joined it under Otherwise, selected, with its own point highlighted. Yes stayed free.
    5. On WFL-4, whose condition has both points joined, selecting it highlights neither.

    Screenshot: ~/compass-uat/sprint-135/COM-2292/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent** (screen only: the builder can already join a new block to a named connection point; it just always picks the first free one). Build after **COM-2287** (the + Add picker), which works in the same files. Steve, 29 Nov.

## What's wrong
With a box selected, adding a block joins it from that box's **first free connection point**. A condition has two, **Yes** and **Otherwise**, so a new block always lands on Yes while it's free. To put one on Otherwise you have to add it, delete the line and draw a new one.

## What people see
- **Selecting a box also highlights one of its connection points**, the one a new block will join: its dot is filled in the selection colour and a little larger, and its label (Yes / Otherwise) turns the same colour and bold. Boxes with one way out (the trigger, an action) highlight their only point, so it always shows where the next block goes.
- **Which one it starts on**: the first free point, as today (Yes before Otherwise).
- **Clicking the other point moves the highlight there**, and the next block joins it. Clicking a point on a box that isn't selected selects that box with that point. Dragging from a point still draws a line by hand, as today; only a click moves the highlight.
- **Only a free point can be highlighted.** A point that already has a line from it can't be chosen: its dot stays plain, and its hover says "Already joined to …". A box with no free points shows none highlighted, and a block added then is placed just below it, not joined. **(My call:** inserting a block into an existing line is a separate change; say if you want it.)
- **Adding a block** (from + Add's picker, COM-2287, or a pinned block, COM-2290) joins the highlighted point. The new block is then selected, with its own first free point highlighted, so you can keep building down a path.
- **The picker says where it will join**: a line at its top reads "Joins after *Check that the evidence is complete* ▸ **Otherwise**", or "Not joined to anything" when nothing is selected and the trigger's point is taken.
- **Nothing selected**: it joins after the trigger when that's free, as today.
- Keys: with a box selected, **←/→** move the highlight between its points. Screen readers hear "Otherwise path: new blocks join here".

## Notes (technical)
- State: `selected: string | null` → `{ step: string, port: Port | null }` (or a parallel `selectedPort`) in `WorkflowBuilder`. On select, `port = freePort(def, id)`. `add()` passes `joinFrom: { id: selected.step, port: selected.port }`; `addStep` already takes `port`.
- `Canvas.tsx` `BlockView`: each `Handle` takes `data-chosen` + style when `port === selectedPort`; `onClick` on the handle (stopPropagation, ignore when a connection drag started) → `onSelectPort(step, port)`. Label row under the box: chosen label bold + primary. Occupied handles: `title` "Already joined to …", not choosable.
- Picker header line from `sentenceOf(selected.step)` + `PORT_WORDS[port]`.
- Tests: model (`addStep` with an explicit port), canvas (click handle moves the choice; occupied handle refused), builder (add joins the chosen port; a new block becomes selected with its first free port).

**Done when:** on staging, as E2E Admin A in E2E Test Company, on a workflow with a condition whose Yes path is joined and Otherwise is free:
- Selecting the condition highlights **Otherwise**.
- Adding *Raise a gap* joins it under Otherwise.
- On a fresh condition with both free, clicking **Otherwise**'s point moves the highlight from Yes, and the next added block joins Otherwise.
- The picker's top line names the box and the path.
- The Browser smoke is green.