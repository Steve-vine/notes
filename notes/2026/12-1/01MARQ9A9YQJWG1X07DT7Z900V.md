---
id: 01MARQ9A9YQJWG1X07DT7Z900V
created: 2026-12-26T08:25:42.46219Z
updated: 2026-12-27T09:48:58.2373Z
type: task
title: The software map's queue says how many titles are mapped correctly while it is searched
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2726
sprint: shmmcvn
comments:
- id: 01MARV1G29C6ZNDZMAN6WWYZ6Z
  author: Steve Vine
  at: 2026-12-26T09:31:20.520947Z
  text: |-
    Pre-UAT on staging 50b576e90 (26 Dec, E2E Test Company): **Passed**.
    Steps: Security Feed ▸ maintenance queue, unsearched, then searched for "SQL Server".
    Seen: unsearched 57 titles, 19 mapped, 38 to map. Searched "SQL Server": still 57 titles and 19 mapped, with 1 to map (SQL Server 2019 LocalDB). Before the fix, the search would have counted the other 56 titles as mapped.
assignee: steve
label: null
priority: medium
task_status: done
---
Found 26 Dec on Moneypenny production. Unfiltered, the software map's maintenance queue says 121 of 1,882 titles are mapped. Searched for "SQL Server", it said 1,780 of 1,882: every title outside the search was counted as mapped. The same count shows on screen when the queue is searched, and in Polaris's security_feed_list_maintenance.

**Done when:**
- A search only narrows the list and its "to map" count. "Mapped" and "titles" stay the company's whole figures.
- Tested against real Postgres.