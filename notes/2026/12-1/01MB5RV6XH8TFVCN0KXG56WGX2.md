---
id: 01MB5RV6XH8TFVCN0KXG56WGX2
created: 2026-12-31T10:03:05.009049Z
updated: 2026-12-31T10:08:30.584128Z
type: task
title: 'Inventory ▸ Overview: the tiles count assets, not fixes ("With known exploits": N assets, x on servers, x on devices), and each opens exactly those assets'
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

Then: "This is the inventory page so it should show asset metrics, E.g. 'With known exploits' and the total number of assets that have known exploits with the subtext x on servers, x on devices - Or just servers if devices aren't available."

## What's wrong
The tiles count missing fixes, but Inventory is about assets, and the lists they open are of assets.

- **Known exploited says 18**: fixes, once per server. On production, 31 Dec: 2 vulnerabilities on 11 servers (CVE-2026-105519 on 11, CVE-2026-145705 on 7).
- **Its link opens 14**: every technology asset missing any fix, known exploited or not. `OverviewTab.tsx`'s `exploited` tile uses `serversLink('missing')`, and the register's Patching filter only offers `missing` and `behind` (`api/v1/containers.py`).
- "Missing fixes" and "Overdue" also show fixes (28,459 and 5,552 on servers) and open assets.

## Fix
1. **Each patch tile's number is how many assets**, with "x on servers · x on devices" under it, each part opening its own list:
   - **With missing fixes**: assets missing any security fix.
   - **With overdue fixes**: assets with a fix past its fix-by target.
   - **With known exploits**: assets missing a fix for a known-exploited vulnerability. Servers only ("x on servers"), as devices' sources don't say which are known exploited. No "0 on devices", which would read as none.
2. A server counts as its technology asset, as the Technology register lists it; a device counts as a device. The total is the two added. An asset with several servers counts once.
3. The Technology register's Patching filter gains **Known exploited**, by the tile's own rule (`server_fixes`, `known_exploited`), and the tile opens it.
4. The Servers / Devices / All switch on the graph still narrows the tiles.
5. **Servers Behind and Devices Behind go**, as With overdue fixes would show the same split. Assumption, to confirm with Steve. Before removing them, check that a device "Behind" and one with an overdue patch are the same devices; if not, use the Behind rule, which is what the Devices list filters by.
6. A server missing fixes that is on no technology asset can't be in the count: say so by the tile ("1 server not on an asset") instead of dropping it silently.

"Missing patches over time" and "Patching against targets" stay as counts of patches: that is what they measure, and their history is kept that way.

## Done when
- Every patch tile's number equals the number of assets in the lists it opens, servers and devices added.
- With known exploits opens only assets missing a known-exploited fix, with the filter shown and clearable.
- Polaris's Inventory figures give the same asset counts.
- A test has an asset holding two servers that each lack two known-exploited fixes, plus an asset missing only ordinary fixes: With known exploits says 1 and lists that one.

On the chain: the figures and the list's filter are API changes. No migration expected.