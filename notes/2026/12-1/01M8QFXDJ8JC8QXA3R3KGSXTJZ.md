---
id: 01M8QFXDJ8JC8QXA3R3KGSXTJZ
created: 2026-12-01T00:26:14.472609Z
updated: 2026-12-01T01:39:27.440434Z
type: task
title: A Decision's words stay inside the diamond, top and bottom lines included, at every size
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2331
sprint: sx39tkg
comments:
- id: 01M8QGHEC0B4K6HE9GWAV50BPE
  author: Steve Vine
  at: 2026-12-01T00:37:10.656862Z
  text: |-
    Built: PR #2342, on auto-merge (screen only).

    What people now see:
    - Every line of a Decision's words stays inside the diamond, first and last included, at its first size and down to its smallest width.
    - Where an end line would touch the edges, the diamond is a little taller; its width and line breaks stay as they were. "Reconfiguration authorisation acknowledged?" goes from 200×80 to 200×102; "Did the backup finish overnight without any errors?" first fits at 240×102.
    - Two-line labels look as before ("Is the change approved?" at 200×80 is unchanged). Canvas, document picture and PDF still share the same lines.

    Why taller rather than narrower end lines: growing keeps every existing line break, and narrower end lines couldn't help a long single word like "Reconfiguration" anyway.

    Worth knowing:
    - A Decision already saved too short keeps crossing its edges until it's next fitted (its label edited, the shape resized, or Tidy up). Opening a flowchart doesn't refit it, so saved diagrams don't change by themselves.
    - A few three-line labels at the first size grow slightly too, and the smallest a two-line Decision can be dragged rises a little (54 → 60 high at width 198); normal sizes are unaffected.
    - A Decision with its words aligned to its top or bottom point keeps the old minimum and can still touch the edge next to that point.
- id: 01M8QM3ESHYYM16F4PNRFKFTBV
  author: Steve Vine
  at: 2026-12-01T01:39:26.641765Z
  text: |-
    Pre-UAT: Passed (staging 66d05ff98, E2E Admin A, E2E Test Company; a draft flowchart, never published, deleted afterwards).
    - "Reconfiguration authorisation acknowledged?": 200×102 at its first size and 198×103 at its smallest width, three lines, the ends of the first and last lines inside the diamond with a visible gap.
    - "Did the backup finish overnight without any errors?": 240×102 at its first size; at its smallest width (119 wide, seven lines) every line inside.
    - "Is the change approved?" at 200×80 stays two lines and keeps that size, as before.
    - Sizes kept after Done and reopening; the draft print preview (PDF) shows every line inside the diamond too.
    Worth knowing: a freshly added Decision starts 160 wide, where "Is the change approved?" wraps to three lines at 160×89.
    Screenshots: ~/compass-uat/sprint-135/COM-2331/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only). Found in the pre-UAT pass of COM-2329, 1 Dec.

## What's wrong
On the flowchart canvas, a Decision with a three-line label (e.g. "Reconfiguration authorisation acknowledged?" at its default 200×80 or its smallest width, or "Did the backup finish overnight without any errors?") has the ends of its first and last lines touching or crossing the diamond's slanted edges, by up to about 2 px. Two-line labels are clear. The words get the middle half of the shape's width, but near its top and bottom points the diamond is narrower than that.

## What people see
- A Decision's words stay inside the diamond, clear of its edges, with the same margin as other shapes: every line, the first and last included, at the default size and down to the smallest.
- Where the words wouldn't fit at the shape's size, the shape grows taller (as it does now for more lines) or the lines wrap narrower near the points, rather than the words crossing the outline.
- The canvas, the document view and the PDF agree (COM-2329's measuring is unchanged).

**Done when:** on staging, as E2E Admin A, Decisions labelled "Reconfiguration authorisation acknowledged?" and "Did the backup finish overnight without any errors?" at their default size and their smallest width show every line inside the diamond when zoomed in, and a two-line label still looks as before.