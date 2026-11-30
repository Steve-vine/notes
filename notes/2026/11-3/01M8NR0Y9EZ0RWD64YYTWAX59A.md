---
id: 01M8NR0Y9EZ0RWD64YYTWAX59A
created: 2026-11-30T08:09:29.646753Z
updated: 2026-11-30T08:53:19.854644Z
type: task
title: Typing "m" in the menu's Find a page types the letter; M closes the menu only when the cursor isn't in Find a page
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2304
sprint: sx39tkg
comments:
- id: 01M8NTH65F1BEPVEESK6Q4T3TP
  author: Steve Vine
  at: 2026-11-30T08:53:19.150945Z
  text: |-
    Built: PR #2314, merged to main (14f03ff9b); staging runs 8a4c681cf. ADR 0152's 29 Nov amendment (§2) and the IA brief's "Choosing from a list" now say so.

    What people now see:
    - In Find a page every letter types, "m" included, even when the box is empty.
    - M closes the menu from the groups or the page tiles. Esc, a click outside and the Compass button close it from anywhere.
    - The number keys still open the pinned pages straight after M.

    Pre-UAT: Passed (staging 14f03ff9b, E2E Admin A):
    - M opened the menu, and typing "monitor" searched with the menu still open.
    - ↓ to a group, then M, closed it.
    - M then 3 opened Actions, the third pin.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent** (screen only). Steve, 30 Nov: the same as COM-2303, in the Compass menu (ADR 0152 §2).

## What's wrong
The menu opens with the cursor in **Find a page**. While that box is empty, M closed the menu, so a search starting with "m" closed it instead of typing.

## What people see
- **In Find a page, every letter types**, M included, whether or not the box is empty.
- **M closes the menu from the groups or the page tiles** (after moving there with the arrows or Tab). **Esc, a click outside or the Compass button** close it from anywhere.
- **M on a page opens the menu**, as now.
- **The number keys 1–8 still open the pinned pages straight after M**, with the cursor in an empty Find a page. No page name starts with a digit, so they never get in the way of a search. Once Find a page has text they type, as now.
- ADR 0152 §2 and the IA brief's *Choosing from a list* say so.

**Done when:** on staging, pressing M and typing "monitor" searches without closing the menu, M from a group closes it, and M then 3 still opens the third pinned page.