---
id: 01M9BZY24YGAZX9VN9P6C0CGGF
created: 2026-12-08T23:31:01.406148Z
updated: 2026-12-09T00:15:03.542372Z
type: task
title: 'A check''s own columns can''t be hidden: the choice isn''t saved and the column comes back (fix-forward, COM-2479)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2482
sprint: sb9n123
comments:
- id: 01M9C0VMMW1MAD0BX8MCCQ7WZN
  author: Steve Vine
  at: 2026-12-08T23:47:10.620459Z
  text: 'Merged as PR #2476 (independent: frontend only). Each of a check''s own columns is now saved by a name the server accepts (e.g. "fact-last-non-interactive-sign-in"), and so is the list itself. That also covers a collected check, whose key has a colon. Hiding the column the list is sorted by still lets the sort go. A new test pins every column and list name to the server''s rules. Goes to staging next; pre-UAT follows.'
- id: 01M9C2EPBP1PGKFTJ4T7VC1RZN
  author: Steve Vine
  at: 2026-12-09T00:15:03.542173Z
  text: |-
    Pre-UAT: Passed. Staging cea7f28b6 (deploy and Browser smoke green 00:11), E2E Test Company, E2E Admin A, 9 Dec 00:13.
    Steps on No dormant accounts (CHB-4): sorted by Days inactive, opened Columns, unticked Last non-interactive sign-in and Days inactive, reloaded, then pressed Reset to default.
    Seen:
    - Both columns disappeared at once, and the sort was let go.
    - Both saves were accepted (no 422).
    - After the reload both were still hidden. The choice is held on the server under "fact-last-non-interactive-sign-in" and "fact-days-inactive" for this check's list, so it follows the person to another browser.
    - Reset to default brought every column back.
    - Item can't be unticked.
    Screenshot: ~/compass-uat/sb9n123/COM-2482/2482-hidden.png.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in pre-UAT of COM-2479 on staging (8 Dec, 23:29, E2E Admin A, No dormant accounts, CHB-4).

## What happens
In Columns, unticking one of the check's own columns (Last non-interactive sign-in, Days inactive, Kind…) doesn't stick: the column stays on screen and nothing is saved. Detail and Note can be hidden. If the list was sorted by that column, the sort is still let go, so the list goes back to its own order while the column stays.

## Why (implementation)
Saved column names must be lower-case letters, digits, `-` and `_`. The list names a check's own column `fact:<heading>` ("fact:Last non-interactive sign-in"), which is also its sort key, so the save is refused with 422 and the screen goes back to what was saved.

## Fix
Name each of the check's own columns by a safe form of its heading (e.g. `fact-last-non-interactive-sign-in`), keeping the server's sort key separate, and translate between the two so that hiding a sorted column still lets the sort go. Test that every column name a check's list can produce is one the server accepts.

## Done when
- [ ] On CHB-4 on staging, hiding Last non-interactive sign-in persists after a reload and in another browser; Reset to default brings it back.
- [ ] Hiding Days inactive while sorted by it hides the column and lets the sort go.
- [ ] A test pins every column name to the server's rule.