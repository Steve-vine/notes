---
id: 01M8MPW355AY4CVD377JNZGH9Q
created: 2026-11-29T22:30:07.781213Z
updated: 2026-11-29T23:28:54.488695Z
type: task
title: A workflow's "Unsaved changes" pill sits on the line above the title, beside its ID and status, so making a change never wraps the title or moves the page down
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2301
sprint: sx39tkg
comments:
- id: 01M8MT7Q58M0PBXPNAQ6W8H35E
  author: Steve Vine
  at: 2026-11-29T23:28:54.440878Z
  text: |-
    Built: PR #2311 (7d10f2f0d), and follow-up PR #2312 (0228c672a). Both are merged, and staging runs 0228c672a.

    What people now see:
    - Unsaved changes sits on the line above the title, after "WFL-n · Disabled".
    - The first fix alone didn't stop the wrap. The real cause was the header's buttons: Discard changes appeared only once something changed, widening the button row and squeezing the title. It now always keeps its place, invisible and unreachable until there's something to discard. The title's width never changes on a change, so nothing moves.

    Pre-UAT: Passed (staging 0228c672a, E2E Admin A, WFL-3):
    - Before the change the title was 70px with the canvas at 247px. After adding a block it was still 70px and 247px.
    - The pill showed beside "WFL-3 · Disabled", and Discard changes appeared in its reserved place.
    - I discarded the change afterwards.

    One trade-off for you to judge: because that space is always reserved, a long name like WFL-3's sits on two lines from the start rather than moving down when you edit. Shorter names are unaffected.

    Screenshot: ~/compass-uat/sprint-135/COM-2301/
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent** (screen only). Steve, 29 Nov, testing sprint 135 on staging 6a4d47c8c (against COM-2288).

## What's wrong
As soon as a change is made, the orange **Unsaved changes** pill appears after the title. On a longer name it overflows the line, so the title wraps and the whole page, canvas included, moves down a line.

## What people see
- **Unsaved changes moves to the line above the title**, after the ID and status: "WFL-3 · Disabled · **Unsaved changes**". That line has room to spare, so the pill appearing or going never changes the title's width, and nothing below it moves.
- The **V3** version pill stays after the name. It is there from the moment the page opens, so it never shifts anything.
- Everything else is as before: the pill shows only while there are unsaved changes, and Discard changes and Save behave as they do now.

**Done when:** on staging, changing a block on WFL-3 (whose name is long) shows Unsaved changes beside "WFL-3 · Disabled" without the title wrapping or the canvas moving.