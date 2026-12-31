---
id: 01MB5QYB1V385RWEVH6MZ7XAM6
created: 2026-12-31T09:47:18.971129Z
updated: 2026-12-31T09:58:23.595829Z
type: task
title: Linux fix look-ups use COM-2774's new index on real data
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2776
sprint: st5307n
assignee: steve
label:
- bug
priority: high
task_status: active
---
## Why

Found in the pre-UAT check of COM-2774 on staging, 31 Dec. The index is built, but on real data the database still chooses to read the whole table. It assumes slow spinning disks, so the index looks marginally dearer (36.0k against 35.9k). The synthetic data used for COM-2774 didn't show this.

## Fix

Tell the database these look-ups run on solid-state storage (`random_page_cost` 1.1), for these look-ups only.

## Measured on staging (one real server's packages, read-only)

- Pages read: 32,600 before, 7,600 after.
- Time with the data in memory: 4.6 s before, 0.14 s after.
- The same 13,107 fixes found either way.

## Done when

- The look-ups on staging use the index without being told to by hand, and find the same fixes.
- The count of whole-table reads on staging stops climbing with them.