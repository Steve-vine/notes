---
id: 01MB5VMWFECB1GJNCMBMSYV7Q2
created: 2026-12-31T10:52:03.438375Z
updated: 2026-12-31T10:52:06.371514Z
type: task
title: 'Inventory ▸ Overview: "Missing fixes" becomes "Missing patches" and counts patches to install, x on servers, x on devices'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2782
sprint: svc4rgm
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Steve, 31 Dec 2026 (testing production):** "What does 'Missing fixes' actually show? Is it missing patches?" Then: "Change it to count missing patches, then broken down by 'x on servers, x on devices', call it 'Missing patches'."

## What's wrong
The tile adds two different things:

- **Servers: 28,459 on 21 servers.** One per vulnerability per server (and per affected package on Linux), from `server_missing_fixes`. One patch closes many: MPWXDATAWH shows 761, and every one of its fixes among the 50 worst is closed by KB5133464 or KB5143584.
- **Devices: 4,060 on 1,123 devices.** One per patch per device, as its worst source lists them. Already patches.

## Fix
1. The tile is called **Missing patches**. Its number is patches to install, servers and devices added, with "x on servers · x on devices" under it, each opening its list as now.
2. **A server's patches are the updates someone would install on it:**
   - **Windows:** one per update (KB), or per fixed build where there's no KB. Where a later cumulative update includes an earlier one for the same product, count only the later. SQL Server and Exchange updates count separately from Windows'.
   - **Linux:** one per installed package needing an update, at the newest fixed version, however many vulnerabilities or versions it covers.
   - A fix not released yet isn't a patch, as now.
3. **Devices** stay as they are.
4. The same patch missing on five machines counts five, as devices already do.
5. Work the server count out where the fixes are judged or in the database, not by loading every fix when the page opens (28,000 rows; see COM-2767).
6. Polaris's Inventory figures give the same number, under the same name.

**Out of scope (Steve, on COM-2778: leave the others as they are):** the Overdue, Servers Behind and Devices Behind tiles, and the panels below.

## Open question for Steve
**"Missing patches over time" and Overdue still count vulnerabilities on servers.** After this change the graph would end near 32,500 under the same name as a tile showing far fewer. Should they change too? Past server days can't be converted, as only totals were kept, so the graph's line would drop on the day it changes.

## Done when
- The tile reads Missing patches, and its number is its server and device counts added.
- A test has a Windows server with many vulnerabilities closed by one KB (counts 1), one missing an earlier and a later cumulative update (counts 1), and a Linux server with one package behind on several vulnerabilities and versions (counts 1).
- On production, a Windows and a Linux server's counts are checked by hand against what their updaters offer.

Goes with COM-2778 (same tiles). On the chain: the figures are an API change, and keeping the count per server may need a migration.