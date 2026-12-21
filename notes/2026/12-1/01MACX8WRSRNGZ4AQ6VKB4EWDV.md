---
id: 01MACX8WRSRNGZ4AQ6VKB4EWDV
created: 2026-12-21T18:19:26.873229Z
updated: 2026-12-21T18:19:33.953527Z
type: task
title: 'Main has two migration heads after COM-2658 and COM-2673 landed together: join them'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2684
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Fix-forward (Track 1).** COM-2658 (#2651) and COM-2673 (#2653) each added a migration after 1058_software_map and both merged green, so main has two Alembic heads and the backstop is red (no deploy until it's fixed).

**Done when**
- One merge migration joins 1059_stale_after_14_days and 1060_software_catalogue; main's backstop is green again.
- Nothing anyone sees changes.