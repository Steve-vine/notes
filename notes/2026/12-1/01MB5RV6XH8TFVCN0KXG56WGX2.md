---
id: 01MB5RV6XH8TFVCN0KXG56WGX2
created: 2026-12-31T10:03:05.009049Z
updated: 2026-12-31T10:03:08.006702Z
type: task
title: 'Inventory ▸ Overview: "Known exploited" says what it counts, and opens only the assets missing a known-exploited fix'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2778
sprint: svc4rgm
assignee: steve
label:
- bug
priority: medium
task_status: todo
---
**Steve, 31 Dec 2026 (testing production):** "On the overview page, 'known exploited' reads 18 but if I click on the link I only see 14 assets, why is that?"

## What's wrong
The tile and its link count different things.

- **The tile counts missing fixes, once per server.** On production, 31 Dec: 2 known-exploited vulnerabilities on 11 servers. CVE-2026-105519 is on 11 and CVE-2026-145705 on 7, so 18.
- **The link opens every technology asset missing any fix**, known exploited or not. `OverviewTab.tsx`'s `exploited` tile uses `serversLink('missing')`, and the register's Patching filter only offers `missing` and `behind` (`api/v1/containers.py`).

So the list includes assets with nothing known exploited, and nothing on it says which ones have. The tile's only note is "On servers: devices' sources don't say".

## Fix
1. The Technology register's Patching filter gains **Known exploited**: assets with a live server missing a known-exploited fix. Same rule as the tile (`server_fixes`, `known_exploited`), so the two can't differ.
2. The tile links to that filter.
3. The tile says what it counts, e.g. 18 with "2 vulnerabilities on 11 servers" under it, linking to the assets. Keep the point that devices' sources don't say.
4. Check the other tiles for the same confusion. "Missing fixes" and "Overdue" also count fixes but open assets; their filters do match, so they may only need the same wording ("on N assets", as "Servers Behind" has).

One asset can hold several servers, and a server may not be on an asset, so the asset count can be lower than the server count. If any server counted is on no asset, say so instead of dropping it silently.

## Done when
- Known exploited opens only assets missing a known-exploited fix, with the filter shown and clearable.
- The tile's wording explains its number without clicking.
- A test has two known-exploited fixes on servers across several assets, plus an asset missing only ordinary fixes: the tile counts the fixes and the list leaves that asset out.

On the chain: the list's filter is an API change. No migration expected.