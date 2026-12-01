---
id: 01M8QAG92E0WTMQCKXMC3ERAVQ
created: 2026-11-30T22:51:41.006124Z
updated: 2026-12-01T01:39:30.188929Z
type: task
title: On the flowchart canvas a shape's words wrap only when they really run out of room, left- or right-aligned as well as centred
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2329
sprint: sx39tkg
comments:
- id: 01M8QBXV3BJ35P87EVWD54JPVQ
  author: Steve Vine
  at: 2026-11-30T23:16:34.026934Z
  text: |-
    Built: PR #2339, on auto-merge (screen only).

    What people now see:
    - As a shape narrows, its words stay on one line until they reach the shape's inner margin; only then does the last word move down.
    - Left-aligned words fill to the right-hand margin and right-aligned to the left, so the big gap on the open side has gone.
    - Decisions, documents, sub-processes and the other shapes keep their words clear of their outlines as before.
    - The canvas, the published view and the PDF break lines in the same places.
    - Shapes already drawn keep their size, and no word that showed whole before is cut short now.

    The cause: line breaks counted every letter at an average width about 8% wider than the font really draws, so lines broke early; centred words hid it by splitting the slack, aligned words showed it all on one side. Now each letter's real width (from the Inter font itself) is used everywhere.

    Note: a published document keeps the picture it was published with, so it shows the new line breaks the next time it's published.
- id: 01M8QFYBCDJ77S6G577WJVG1N2
  author: Steve Vine
  at: 2026-12-01T00:26:45.005612Z
  text: |-
    Pre-UAT: Passed, except Decision shapes, logged as COM-2331 (staging f301f597e, E2E Admin A; a draft flowchart, never published, deleted afterwards).
    - Step, centred: one line down to 460 px; the first break at 440 px, exactly when the sentence no longer fits inside the margin. At every width no line broke while its next word would still have fitted, and none ran past the margin.
    - Step, left- and right-aligned: the same breaks; the gap on the open side was always narrower than the next word.
    - Document shape: words stay inside the outline down to its smallest size.
    - Draft print preview (PDF): every shape breaks its lines exactly as on the canvas.
    - Decision: FAILED. With a three-line label the ends of the top and bottom lines touch or cross the diamond's slanted edges by up to ~2 px (two-line labels are clear). The wrapping is right; the diamond narrows towards its points. Fix in COM-2331.
    Screenshots: ~/compass-uat/sprint-135/COM-2329/
- id: 01M8QM3HAG9ER39676MC7KRDXR
  author: Steve Vine
  at: 2026-12-01T01:39:29.232111Z
  text: 'Decision shapes now pass too, after COM-2331 (staging 66d05ff98): every line of a three-line Decision sits inside the diamond at its first size and smallest width, on the canvas and in the draft PDF. COM-2329 as a whole passes.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only). Steve, 30 Nov, while testing.

## What's wrong
Shrinking a shape on the flowchart canvas wraps its words onto another line while there's still plenty of room in it. It's worst when the words are left- or right-aligned: there's a clear gap on the open side when the line breaks.

## What people see
- A shape's words stay on one line until they actually reach the shape's inner edge, the same margin from the edge whatever the alignment. As the shape gets narrower, a word moves down only when it would otherwise touch that margin or the shape's own outline (a decision's points, a sub-process's bars, a document's wave and so on, as now).
- Left-aligned words fill to the right-hand margin; right-aligned words fill to the left-hand margin. The gap on the open side is no bigger than the margin on the aligned side.
- What you see on the canvas is what the published document and its PDF show: the same line breaks, so nothing re-wraps when it's printed.
- Shapes already drawn keep their size; only where their lines break can change, and only when there was room to spare.

*Technical (likely cause):* where a line breaks is worked out from an estimated average character width and a fixed margin on both sides (`render.ts` charWidth / `insetOf`). The estimate runs wider than the real text, so lines break early, and the margin is applied symmetrically even when the text is aligned to one side. Measure the real text width instead, and keep the canvas, the document view and the PDF on the same measurement.

**Done when:** on staging, as E2E Admin A, a step with a long sentence, shrunk slowly on the canvas, breaks its first line only when the words reach the margin: centred, left-aligned and right-aligned; a decision and a document shape still keep their words clear of their outline; and the published view and PDF break the lines in the same places as the canvas.