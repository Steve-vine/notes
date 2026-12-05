---
id: 01M921GH99YZ1RZ8VH365AEVDN
created: 2026-12-05T02:46:10.98542Z
updated: 2026-12-05T03:00:39.948557Z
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