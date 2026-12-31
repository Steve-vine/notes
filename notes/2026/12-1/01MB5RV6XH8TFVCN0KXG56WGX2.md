---
id: 01MB5RV6XH8TFVCN0KXG56WGX2
created: 2026-12-31T10:03:05.009049Z
updated: 2026-12-31T14:32:49.499128Z
type: task
title: 'Inventory ▸ Overview: "Known exploited" becomes "Assets with known exploits", the number of assets, and opens exactly those assets'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2778
sprint: svc4rgm
comments:
- id: 01MB64J3AXHKNQWYPDER8GSR0A
  author: Steve Vine
  at: 2026-12-31T13:27:49.341711Z
  text: 'Built, PR #2760. The tile is now "Assets with known exploits". It counts assets, says how many servers that is, names any server not on an asset, and opens exactly those assets (Technology''s Patching filter has a new choice for it).'
- id: 01MB68942VBNMR36CCWZ392VYR
  author: Steve Vine
  at: 2026-12-31T14:32:49.498923Z
  text: |-
    Pre-UAT on staging 33cd8ebda, 31 Dec, E2E Test Company: Passed. Assets with known exploits says 1, "1 server", and opens one asset, mpwxautomate, with the Known exploited filter shown. Staging has no server off an asset, so that wording is covered by tests only.
    Screenshot: ~/compass-uat/sprint-147/COM-2778/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Steve, 31 Dec 2026 (testing production):** "On the overview page, 'known exploited' reads 18 but if I click on the link I only see 14 assets, why is that?"

Then: "This is the inventory page so it should show asset metrics, E.g. 'With known exploits' and the total number of assets that have known exploits with the subtext x on servers, x on devices - Or just servers if devices aren't available."

Then the final name, with the other tiles' (COM-2782): "Known exploited - Assets with known exploits".

## What's wrong
- **The tile says 18**: one per vulnerability per server. On production, 31 Dec: 2 vulnerabilities on 11 servers (CVE-2026-105519 on 11, CVE-2026-145705 on 7).
- **Its link opens 14**: every technology asset missing any patch, known exploited or not. `OverviewTab.tsx`'s `exploited` tile uses `serversLink('missing')`, and the register's Patching filter only offers `missing` and `behind` (`api/v1/containers.py`).

## Fix
1. The tile is renamed **Assets with known exploits**. Its number is how many assets are missing a patch for a known-exploited vulnerability.
2. Under it: "x servers". Servers only, as devices' sources don't say which patches are known exploited. No "0 devices", which would read as none.
3. A server counts as its technology asset, as the Technology register lists it. An asset with several servers counts once.
4. The Technology register's Patching filter gains **Known exploited**, by the tile's own rule (`server_fixes`, `known_exploited`), and the tile opens it.
5. A server missing such a patch that is on no technology asset can't be in the count: say so by the tile ("1 server not on an asset") instead of dropping it silently.

The other tiles are COM-2782's.

## Done when
- Assets with known exploits' number equals the number of assets in the list it opens.
- That list holds only assets missing a patch for a known-exploited vulnerability, with the filter shown and clearable.
- Polaris's Inventory figures give the same asset count.
- A test has an asset holding two servers that each lack patches for two known-exploited vulnerabilities, plus an asset missing only ordinary patches: the tile says 1 and lists that one.

On the chain: the figure and the list's filter are API changes. No migration expected.