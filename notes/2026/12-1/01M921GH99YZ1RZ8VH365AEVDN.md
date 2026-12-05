---
id: 01M921GH99YZ1RZ8VH365AEVDN
created: 2026-12-05T02:46:10.98542Z
updated: 2026-12-05T03:59:16.255179Z
type: task
title: A report's answer keeps its page bar frozen at the bottom of the screen, like Users
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2442
sprint: s5b5ggc
comments:
- id: 01M922B188V0MAQEY791K9Y9QB
  author: Steve Vine
  at: 2026-12-05T03:00:39.304165Z
  text: |-
    Built and merged: PR #2441 (57ef65e0e), 5 Dec 02:59 UTC. No migration, no API change.

    What people now see:
    - A report's answer (e.g. "Inactive users") works like Access Control ▸ Users. The report's header (Run, Download, Duplicate, Edit, Delete), the "What it asks" and Schedule cards and any warning about the answer stay put at the top. Only the rows scroll, with their column headings pinned, and the page bar stays at the bottom of the screen (above Polaris when open).
    - History now sits below the answer's rows, in the same scrolling area.
    - Paging, Per page, the page in the address and the remembered size are unchanged.

    Notes: **Steve to judge on staging:** the fixed top (header plus two cards, which stack on a narrow window) is fairly tall, so a small laptop shows fewer rows than Users. If it's too tall, the two cards could move into the scrolling area.

    Pre-UAT on staging after deploy: "Inactive users" bar stays at the bottom while rows and History scroll; moves above Polaris when open.
- id: 01M925PBRZMYT5VBC4RXC7PSWN
  author: Steve Vine
  at: 2026-12-05T03:59:16.254972Z
  text: |-
    Pre-UAT on staging 1ce6ecd41 (5 Dec): **Passed.**
    Steps (E2E Admin A, E2E Test Company, 1440×900): Access Control ▸ Reports ▸ "Inactive users" (not run): measured the bar before scrolling, rows scrolled 900 px, scrolled to History; Next, Page 4; Per page 100 and reload; Polaris open; compared with Users.
    Seen: "1–50 of 193 | ← Previous | 1 2 3 4 | Next → | Per page 50"; the bar's top stays at 841 px in every state (same as Users); the window never scrolls, only the rows and History do; header, "What it asks", Schedule and the column headings stay put. Page 2 in the address (?offset=50) "51–100 of 193"; Page 4 "151–193 of 193", Next greyed. Per page 50/100/200/500; 100 → page 1, kept after reload. With Polaris open the bar moves above it (616 px).
    Rows visible: report ~13 (40 px rows, rows start at 270 px) vs Users ~12 (49 px rows, start at 214 px): about the same at this size; a smaller laptop shows fewer.
    Seen once, not repeated in three tries: soon after loading ?offset=50 the page went back to Access Control ▸ Reports without a click. Steve: say if you see it.
    Screenshots: ~/compass-uat/sprint-136/COM-2442/ (inactive-users-top, -rows-scrolled, -history-scrolled, -polaris-open, users-for-comparison).png
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Fix-forward from COM-2441's pre-UAT (staging 1a762fd52, 5 Dec).**

Access Control ▸ Reports ▸ a report's answer (e.g. "Inactive users", 193 rows) now has the standard page bar, but it sits below the last row and scrolls away with the list: off screen until you scroll to the end (measured at 2317 px with the screen ending at 900 px). COM-2441 lists it as a full-screen list, so the bar should be frozen at the bottom like Access Control ▸ Users (holds still at ~841 px).

## What people see
- On a report's answer, the head stays put, only the rows scroll, and the page bar stays at the bottom of the screen (above Polaris when open), as on Users.
- Paging, Per page, the page in the address and the remembered size are unchanged.

## Done when
- On staging, "Inactive users" (or any report with more than 50 rows) shows the bar at the bottom of the screen while the rows scroll.
- The screen uses ScreenFrame Head/Body/Footer (see brief/information-architecture.md, "A register's head stays put"); Vitest covers that the bar is in the frame's footer.

Independent: frontend only, no migration, no API change. Screenshot: ~/compass-uat/sprint-136/COM-2441/access-report-answer-bar-not-frozen.png