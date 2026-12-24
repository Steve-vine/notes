---
id: 01MAKMC56KV36JWC6WN253PRPH
created: 2026-12-24T08:58:37.651225Z
updated: 2026-12-24T08:59:08.650263Z
type: task
title: 'A Vulnerabilities feed''s findings left on Unmatched are hard to see: its last run doesn''t say how many, and Latest reads filtered by source drops its reads when other sources are busy'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2710
sprint: shmmcvn
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found on 24 Dec on staging (462983458), checking the Automox feeds Steve approved.

**What was seen (Test Company)**
- "Automox · Missing critical, high and medium patches (servers)" last ran on 23 Dec at 20:24, "applied", with new 0, unmatched 39, closed 4, open before 910.
- The Register, the Overview's figures by source, and Latest reads filtered to that source all showed nothing from it.
- It turned out that all 1,150 of its findings wait on Unmatched, on 52 servers Test Company's Inventory doesn't know. That part is by design (ADR 0202 §2–3). But nothing on the feed said so.

**Two problems**
1. **The run summary hides where findings went.**
   - "unmatched 39" counts servers, and the 1,150 findings left on Unmatched aren't shown.
   - Its figures mix units: open before and closed are findings, while new and updated are vulnerabilities.
   - A run can read "applied, new 0" while 238 new findings went to Unmatched.
2. **Latest reads filtered by source misses the source.**
   - The reads list returns the company's newest 50 reads across every source, then filters by source.
   - Test Company has had 289 reads since that feed's read, 236 of them from one feed, so a daily feed's read never shows.
   - Code: `api/v1/vulnerability_imports.py` `list_imports` (`.limit(50)`), and `assistant/tools/vulnerabilities_sources.py`.

**Done when**
- A Vulnerabilities feed's last run, on the Collection feed screen and in Polaris's list of feeds, says in words how many findings it left on Unmatched and on how many targets. For example: "1,150 findings on 39 servers wait on Unmatched". It sits beside new and updated vulnerabilities, with each figure labelled for what it counts (findings or vulnerabilities).
- Latest reads, on the screen and in Polaris, given a source lists that source's newest reads, however many reads other sources have made since. The source filter is applied before the limit.
- Tests for both.