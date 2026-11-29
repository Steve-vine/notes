---
id: 01M8MA1GS5ZR7HN4J1HMDQEDDJ
created: 2026-11-29T18:45:54.085065Z
updated: 2026-11-29T21:19:09.35242Z
type: task
title: 'A workflow box with a problem still shows when it''s selected: the red problem mark becomes a ring just outside the box''s own border, which keeps turning blue when selected (and green on a test''s path)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2291
sprint: sx39tkg
comments:
- id: 01M8MC0FAXFZ0VBDKY8774FJFC
  author: Steve Vine
  at: 2026-11-29T19:20:16.989055Z
  text: |-
    Built: PR #2295, merged to main (827040039). It goes to staging with the sprint's deploy.

    What people now see: a box's own border shows selected (blue) or on a test's path (green), as for any box. A problem is a 2px red ring just outside that border, with a small gap and rounded corners to match. A selected box with a problem reads as blue inside red. The ring is drawn around the box rather than on it, so a box a test faded as "not reached" keeps its ring at full strength. The warning icon and the line saying what's missing are unchanged.

    Differs from the task: nothing.
- id: 01M8MJT4H8T35M4TVV33SRSXN9
  author: Steve Vine
  at: 2026-11-29T21:19:09.352195Z
  text: |-
    Pre-UAT: Passed (staging cca5f016d, E2E Admin A, E2E Test Company, 29 Nov).

    Steps and what I saw: WFL-4 ("has problems") shows its condition with a red ring just outside its border, the warning icon and "Say what the items must meet". Clicking the condition gave it a blue border inside the red ring, and its settings opened over the right of the canvas. On a new unsaved workflow, two incomplete boxes (trigger and condition) each had their ring, and the selected one also had its blue border.

    Not checked: the test-path green inside the ring, and dark mode. Both are covered by the component tests.

    Screenshots: ~/compass-uat/sprint-135/COM-2291/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only, one component). Steve found it on 29 Nov. It can go in any order with COM-2287, which touches the same canvas file; the change here is small.

## What's wrong
A box on the workflow canvas has one border, and it shows one state at a time. **Red** (something missing) wins over **blue** (selected) and **green** (on the test's path). So a box with a problem looks the same selected or not, and on a canvas with several red boxes you can't tell which one's settings are open.

## What people see
- **The box's own border shows selection and testing, as for any box:** blue and thicker when it's selected, green when it's on the test's path, plain otherwise. A problem no longer changes it.
- **A problem is a red ring outside the box**: 2px of red, with a small gap of the canvas background between it and the box's border, following the rounded corners. So a selected box with a problem has a blue border inside a red ring.
- Everything else about a problem stays: the red warning icon at the top right of the box and the red line saying what's missing.
- A box faded as "not reached" by a test keeps its red ring at full strength, so a problem never fades out of sight.
- It holds in light and dark mode, and when zoomed in or out.

## Notes (technical)
- `workflows/builder/Canvas.tsx` `BlockView`: take `flagged` out of the `borderColor`/`borderWidth` chain (selected → primary, matched → green, else default). Add `outline: 2px solid var(--mantine-color-red-filled); outlineOffset: 3px` when flagged. `outline` follows `border-radius` in current browsers and doesn't move the layout or the handles. If the faded `opacity` would fade the ring, draw the ring on a wrapper outside the faded `Paper`.
- Check React Flow's own selected styling doesn't add a second outline (`.react-flow__node.selected`).
- Canvas tests: a flagged + selected block has the primary border and the red outline. Keep `data-flagged` for e2e.

**Done when:** on staging, as E2E Admin A in E2E Test Company, a workflow with two incomplete boxes shows both with a red ring outside their border. Clicking one turns its own border blue inside the ring while the other stays plain inside its ring. Running Test colours a reached box's border green with its red ring still outside. Both hold in dark mode.