---
id: 01MB5RV6XH8TFVCN0KXG56WGX2
created: 2026-12-31T10:03:05.009049Z
updated: 2026-12-31T10:46:41.146404Z
type: task
title: 'Inventory ▸ Overview: "Known exploited" becomes "With known exploits", the number of assets, and opens exactly those assets'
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

Then, on changing the other tiles too: "No, leave the other as is, I just want the known exploited changed for now."

## What's wrong
- **The tile says 18**: missing fixes, once per server. On production, 31 Dec: 2 vulnerabilities on 11 servers (CVE-2026-105519 on 11, CVE-2026-145705 on 7).
- **Its link opens 14**: every technology asset missing any fix, known exploited or not. `OverviewTab.tsx`'s `exploited` tile uses `serversLink('missing')`, and the register's Patching filter only offers `missing` and `behind` (`api/v1/containers.py`).

## Fix
1. The tile is renamed **With known exploits**. Its number is how many assets are missing a fix for a known-exploited vulnerability.
2. Under it: "x on servers". Servers only, as devices' sources don't say which patches are known exploited. No "0 on devices", which would read as none.
3. A server counts as its technology asset, as the Technology register lists it. An asset with several servers counts once.
4. The Technology register's Patching filter gains **Known exploited**, by the tile's own rule (`server_fixes`, `known_exploited`), and the tile opens it.
5. A server missing such a fix that is on no technology asset can't be in the count: say so by the tile ("1 server not on an asset") instead of dropping it silently.

**Out of scope (Steve):** the other tiles (Missing fixes, Overdue, Servers Behind, Devices Behind) and the panels below stay exactly as they are.

## Done when
- With known exploits' number equals the number of assets in the list it opens.
- That list holds only assets missing a known-exploited fix, with the filter shown and clearable.
- Polaris's Inventory figures give the same asset count.
- The other tiles are unchanged.
- A test has an asset holding two servers that each lack two known-exploited fixes, plus an asset missing only ordinary fixes: With known exploits says 1 and lists that one.

On the chain: the figure and the list's filter are API changes. No migration expected.