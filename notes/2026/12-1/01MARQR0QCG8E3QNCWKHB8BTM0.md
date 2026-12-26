---
id: 01MARQR0QCG8E3QNCWKHB8BTM0
created: 2026-12-26T08:33:44.17271Z
updated: 2026-12-26T08:35:33.676945Z
type: task
title: The software move names the discovered titles behind an entry's product when it can't move it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2727
sprint: shmmcvn
assignee: steve
priority: medium
task_status: active
---
Found 26 Dec on Moneypenny production. SFT-186 "Microsoft SQL Server Extension" and SFT-219 "Kerberos Configuration Manager for SQL Server" are read as SQL Server "from discovered titles". They can't move: "a second entry for SQL Server, but it has no version". Rules on each entry's own name (exact, and starts with) change nothing, because the deciding titles are something else, and nothing on screen or in Polaris says what they are.

**Done when:**
- When an entry's product came from discovered titles and the entry can't move, its problem names those titles (with publisher), so a person or Polaris can write the rule that places it.
- Tested against real Postgres.
- After the release, SFT-186 and SFT-219 are placed on Moneypenny using what it shows.