---
id: 01MAENQ3KQMT0YYY7FDFKNJA8X
created: 2026-12-22T10:45:52.887087Z
updated: 2026-12-22T13:32:03.838249Z
type: task
title: 'Vulnerabilities coverage: "no detecting source" counts don''t match the lists they open (Workstations 10 vs 9; Servers 36 vs 26)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2687
sprint: shmmcvn
comments:
- id: 01MAETHVKZDA4Y7B25VP3QPJCW
  author: Steve Vine
  at: 2026-12-22T12:10:23.743262Z
  text: |-
    Merged: PR #2677 (6214b34c1). No migration.

    **Why the counts differed:**
    - Workstations: the card counted DEV-982, the second E2E-LT-09, which is gone from every source. The Devices list leaves gone devices out.
    - Servers: the card counted technology assets that had been deleted. E2E has 10 deleted Live ones and 3 deleted Decommissioned ones, which is the gap between 36 and 26.

    **What changed:**
    - The card now leaves out what its lists leave out: deleted assets, decommissioned assets and gone devices.
    - The Technology assets coverage filters ("no detecting source", "stale source") also leave out decommissioned assets, so a decommissioned one can't appear in a list the card doesn't count.
    - On E2E, each count should now equal the rows its link opens. A test checks the card against the list.

    Not on staging yet.
- id: 01MAEZ7CVY872YAB14E27J5XWZ
  author: Steve Vine
  at: 2026-12-22T13:32:03.838072Z
  text: |-
    Pre-UAT recheck, 22 Dec (staging 83a6c5677), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw, card count against the rows its link opens:
    - Workstations, "9 devices with no detecting source" → Devices, "9 of 36 devices match", 1–9 of 9 (E2E-LT-08, LT-09, LT-27, LT-29, MAC-01 to MAC-05). The gone second E2E-LT-09 is no longer counted (it was 10 before).
    - Workstations, "4 stale" → "4 of 36 devices match".
    - Servers, "28 servers with no detecting source" → Technology assets, "28 technology assets match", 1–28 of 28 (it was 36 before).
    - Servers, "6 stale" → "6 technology assets match".
    Every count equals its list.

    Screenshots: ~/compass-uat/sprint-144/COM-2687/ and the server lists in ~/compass-uat/sprint-144/COM-2686/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in the pre-UAT pass on 22 Dec (staging d8ad002dc), E2E Test Company, while checking COM-2670. COM-2670's "Done when" says the count and the list always agree.

**What happens**
- Coverage card, Workstations: "10 devices with no detecting source". The link opens Inventory ▸ Devices filtered to No detecting source, which reads "9 of 36 devices match" (E2E-LT-08, LT-09, LT-27, LT-29, MAC-01 to MAC-05). The tenth appears to be a second E2E-LT-09 record (DEV-982, SentinelOne only) that is gone from every source (last seen 10 Dec): the card counts it but the Devices list leaves gone devices out.
- Coverage card, Servers: "36 servers with no detecting source". Technology assets of kind System with No detecting source come to 26 across both environments (23 production, 3 non-production); 28 of every kind. (The link itself is broken, see the companion bug; this was counted by asking the list directly.)
- The "stale" counts do match: Workstations 4 = 4, Servers 6 = 6.

**Done when**
- Each coverage count equals the number of rows in the list its link opens, for devices and for servers: either the card leaves out what the list leaves out (gone devices, decommissioned assets), or the list shows it.

Screenshots: ~/compass-uat/sprint-144/COM-2670/01-coverage-card.png, 02-no-detecting-source-list-9.png