---
id: 01M9BZY24YGAZX9VN9P6C0CGGF
created: 2026-12-08T23:31:01.406148Z
updated: 2026-12-08T23:31:03.434143Z
type: task
title: 'A check''s own columns can''t be hidden: the choice isn''t saved and the column comes back (fix-forward, COM-2479)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2482
sprint: sb9n123
assignee: steve
label:
- bug
priority: medium
task_status: active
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