---
id: 01MB5JP1FXT2N5DBJSJW0RR7CQ
created: 2026-12-31T08:15:24.157962Z
updated: 2026-12-31T10:40:05.763218Z
type: task
title: Checking Linux servers for missing fixes reads a whole 1 GB table each time
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2774
sprint: st5307n
comments:
- id: 01MB5PDN0BH9KRMD4NZBG5XTMC
  author: Steve Vine
  at: 2026-12-31T09:20:43.531193Z
  text: |-
    Cause: each look-up asks for fixes by package name or by a binary the fix ships, and only the first had an index, so the whole table was read. The check for "do we hold any fixes for this release?" also counted hundreds of thousands of rows to answer yes or no.

    Fix: an index on the binaries (migration 1076), and the check now stops at the first row.

    Measured on a synthetic local table of production's size (770,000 rows): one server's look-up went from 6.0 s to 0.4 s, and the check is instant. The index is 68 MB and took 8 s to build. On production's standby, one real server's 1,080 package names match only 2 to 7% of each release's rows, so most of the reading should go. The database cache size is not part of this task.

    To check on production after the release: the count of whole-table reads stops climbing.

    PR #2754.
- id: 01MB5TYS9NVBG12V8KG2RG3NFQ
  author: Steve Vine
  at: 2026-12-31T10:39:59.285598Z
  text: |-
    **Pre-UAT: Passed on staging, with COM-2776** (staging-20261231-1019, 31 Dec).

    On its own this task wasn't enough: the index was built, but on staging's real data the database still read the whole table. COM-2776 fixes that, and the results are on that task. The two must be released together.
assignee: steve
label: null
priority: high
task_status: review
---
Found 31 Dec on production (0.71.0), read-only, while looking into slow Inventory and Vulnerabilities pages and the Stuck general queue.

**What was found**
- `feed_item_distribution_fixes` is 988 MB (769,283 rows). It accounts for 13.32bn of the 15.53bn blocks read from disk across all tables (about 86%), over 529,172 sequential scans. The counters are cumulative and their start date isn't recorded.
- `core/security_feed/linux_exact.py`: `missing()` and `relevant()` filter on ecosystem AND (package in names OR `binaries` has any of names). `binaries` has no index, so the OR cannot use the package index. EXPLAIN on production with two names each side: Parallel Seq Scan.
- `missing()` runs per server, per 1,000 package names. `covered()` counts every row of a release only to learn whether one exists.
- The table was not being scanned during the check (08:14 to 08:15), so it is not what slowed the pages at that moment. Whether it caused the 07:14 to 07:35 spike is not established.

**To do**
- Make the lookup avoid the full scan. Candidates: a GIN index on `binaries`, or a separate indexed table of binary names; split the OR if the planner still scans. Prove with EXPLAIN on production-sized data and real package lists (hundreds of names), not two names.
- `covered()`: use EXISTS.

**Done when**
- Judging a Linux server does no sequential scan of this table on production-sized data.
- The servers' missing fixes are the same before and after.

**Related, not part of this task (Steve's decisions)**
- Production database disk: gp2, 50 GiB, 150 reads/s baseline, burst used up.
- Postgres `shared_buffers` is the 128 MB default for a 4.2 GB database; the cache hit rate is 53%.