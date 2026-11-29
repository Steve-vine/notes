---
id: 01M8M3QWKN42CSHRAPDTKVJ0C4
created: 2026-11-29T16:55:47.061466Z
updated: 2026-11-29T16:55:49.125182Z
type: task
title: 'Event log changes from testing: break-glass is Info, a vulnerability raised to Critical is logged, and the log is kept through a restore other than the full one'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2282
sprint: stm49ky
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent** (follows COM-2261). Steve, 29 Nov 2026, after sprint 134's pre-UAT.

## What changes
- **A break-glass sign-in is Info**, not Alert. (It's worth recording, not a security alert in itself.)
- **A vulnerability raised to Critical is logged** (Alert), as one newly recorded at Critical already is: "<VUL-n> <title> raised to Critical (was High)". The same grouping applies when many are raised in one save.
- **The Event log is kept through a restore**, as the backups list is: entries from before the restore and the restore's own stay. Only the full restore (the one that replaces everything, "nuclear") takes the log back with the data, as today.

**Done when:** on staging, a break-glass sign-in logs Info; raising a vulnerability's severity to Critical logs an Alert; and after a restore that isn't the full one, the Event log still holds what it held before, plus the restore's entries.