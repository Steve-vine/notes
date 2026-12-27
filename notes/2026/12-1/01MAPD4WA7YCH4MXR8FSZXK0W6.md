---
id: 01MAPD4WA7YCH4MXR8FSZXK0W6
created: 2026-12-25T10:50:02.439955Z
updated: 2026-12-27T09:48:50.662971Z
type: task
title: The software move's dry run says "already moved" for a release line it has already added
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2725
sprint: shmmcvn
comments:
- id: 01MAPJQQB8B21YN6DP3GQ3ADGZ
  author: Steve Vine
  at: 2026-12-25T12:27:42.823895Z
  text: |-
    Pre-UAT: **Passed** on staging b752705f7, E2E Test Company.
    Steps:
    1. Ran the dry run: six entries would become release lines (SFT-28 24H2, SFT-29 26H2, SFT-55 23H2 of SFT-27; SFT-32 .NET 8 of SFT-31; SFT-33 2019 of SFT-17).
    2. Moved for real.
    3. Ran the dry run again: all six now read "already moved", with their line and catalogue entry still shown. The catalogue entries and the Edge rule read "already moved" too. Entries with no product still show their problem, unchanged.
assignee: steve
label: null
priority: medium
task_status: done
---
Found 25 Dec after moving Moneypenny's 97 Software entries on production. A fresh dry run shows the 27 catalogue entries and 35 rules as "already moved". The 70 entries that became release lines still say "release line", as if they'd be added again. They wouldn't: the move skips a release line its catalogue entry already has. The plan just doesn't say so.

**Done when:**
- An entry whose release line its catalogue entry already has reads "already moved" in the dry run, and in the move's own answer.
- An entry whose line isn't there yet still reads "release line".
- Tested against real Postgres: move, then dry run again.