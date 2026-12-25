---
id: 01MAPD4WA7YCH4MXR8FSZXK0W6
created: 2026-12-25T10:50:02.439955Z
updated: 2026-12-25T10:51:54.007715Z
type: task
title: The software move's dry run says "already moved" for a release line it has already added
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2725
sprint: shmmcvn
assignee: steve
priority: medium
task_status: active
---
Found 25 Dec after moving Moneypenny's 97 Software entries on production. A fresh dry run shows the 27 catalogue entries and 35 rules as "already moved". The 70 entries that became release lines still say "release line", as if they'd be added again. They wouldn't: the move skips a release line its catalogue entry already has. The plan just doesn't say so.

**Done when:**
- An entry whose release line its catalogue entry already has reads "already moved" in the dry run, and in the move's own answer.
- An entry whose line isn't there yet still reads "release line".
- Tested against real Postgres: move, then dry run again.