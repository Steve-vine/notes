---
id: 01M8MJB2HVFEZRYZC8M2YSB86G
created: 2026-11-29T21:10:55.803007Z
updated: 2026-11-29T22:14:06.870254Z
type: task
title: 'Workflow builder polish from pre-UAT: the canvas keeps to the window when the title wraps, a new block is brought into view, Blank''s tile says it starts empty, and a workflow opened by its ID no longer flashes "Workflow not found"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2294
sprint: sx39tkg
comments:
- id: 01M8MNYQXZNHRZ90WH90JZYEZB
  author: Steve Vine
  at: 2026-11-29T22:14:06.015833Z
  text: |-
    Built: PR #2303 (d38326347), and follow-up PR #2307 (6a4d47c8c) after the first fix didn't hold on staging. Both are merged, and staging runs 6a4d47c8c.

    What people now see:
    1. The canvas keeps to the window when the title wraps. The first fix watched the whole page, which never changes size in this app because its content scrolls inside it. The follow-up watches every box from the canvas up to the page; on staging, the page's content box grows 814 → 849px when the title wraps.
    2. A selected block, clicked or just added, is moved just into view on every side, clear of the floating settings, and again if the canvas shrinks under it. A block already in view doesn't move, and dragging never pans the canvas.
    3. Blank reads "Nothing on the canvas yet: start with + Add (or A)."
    4. Opening a workflow by its ID shows loading until the company is known: no more "Workflow not found" flash.

    Pre-UAT: Passed (staging 6a4d47c8c, E2E Admin A, E2E Test Company):
    - On WFL-3, adding a block brought up the Unsaved changes pill and wrapped the title onto two lines (70px). The canvas then ran from 247px to 884px in a 900px window, zoom controls visible.
    - The new Log Event block, added with nothing selected, appeared on screen (809–875px), selected, inside its red ring. I discarded the change afterwards.
    - Blank's tile shows the new wording.
    - Opening /automation/workflows/WFL-2 went Workflows → loading → the workflow, never "Workflow not found".

    Screenshot: ~/compass-uat/sprint-135/COM-2294/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only). A fix-forward found in Claude's pre-UAT of sprint 135 on staging cca5f016d (29 Nov), against COM-2287 and COM-2288.

## What's wrong
1. **The canvas runs past the bottom of the window when the title wraps.** On WFL-3, after Edit details gave it a longer name, the title wrapped onto a second line. That pushed the canvas down 35px, but its height wasn't measured again, so its bottom (and the zoom controls) sat at 919px in a 900px window.
2. **A newly added block can land out of sight.** With nothing selected and the trigger's point already joined, a block added from the picker is placed below everything else, here off the bottom of the canvas. It is selected and its settings open, but you can't see the box.
3. **Blank's tile still says "A trigger, and nothing joined to it yet."** Since COM-2287 Blank starts with nothing on the canvas.
4. **Opening a workflow by its ID (WFL-2) flashes "Workflow not found"** for a moment (30–150ms, once for a couple of seconds) while the company loads, before the page appears. This predates the sprint (COM-1891's lookup by ID), but is a one-line fix.

## Fix
1. Measure the canvas's height again whenever anything above it changes size (watch the page, not only the canvas's parent).
2. When a block is selected (added, or chosen from its sentence), pan the canvas just enough to show it whole, clear of the floating settings panel. This extends COM-2287's pan-out-from-under-the-panel to every side.
3. Blank's hint: "Nothing on the canvas yet: start with + Add (or A)."
4. While a workflow is opened by its ID and the company isn't known yet, show the page as loading rather than "not found".

**Done when:** on staging, renaming a workflow so its title wraps keeps the canvas inside the window. A block added with nothing selected appears in view. Blank's tile says it starts empty. Opening /automation/workflows/WFL-2 shows loading and then the workflow, never "Workflow not found".