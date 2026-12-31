---
id: 01MB5JP1FXT2N5DBJSJW0RR7CQ
created: 2026-12-31T08:15:24.157962Z
updated: 2026-12-31T08:50:41.280923Z
type: task
title: Checking Linux servers for missing fixes reads a whole 1 GB table each time
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2774
sprint: st5307n
assignee: steve
priority: high
task_status: active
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