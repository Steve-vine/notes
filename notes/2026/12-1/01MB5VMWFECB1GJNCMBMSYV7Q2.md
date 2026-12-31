---
id: 01MB5VMWFECB1GJNCMBMSYV7Q2
created: 2026-12-31T10:52:03.438375Z
updated: 2026-12-31T11:22:03.66211Z
type: task
title: 'Inventory ▸ Overview: "Assets with missing patches" and "Overdue patches" replace Missing fixes and Overdue, the Behind tiles go, and the graph counts patches to install'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2782
sprint: svc4rgm
comments:
- id: 01MB5XBTGEA49T353VGE7R6D42
  author: Steve Vine
  at: 2026-12-31T11:22:03.661862Z
  text: 'Clarifying points 6 and 8: on Overdue patches, "N servers" counts technology assets, the same way Assets with missing patches does, so it equals the list it opens. That is what Servers Behind''s own subtext said ("On N technology assets"), not its headline number, which counted servers and can be higher when one asset holds several. "N devices" is what Devices Behind said. Where "Done when" says the machine counts match the Behind tiles, read it this way.'
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Steve, 31 Dec 2026 (testing production):** "What does 'Missing fixes' actually show? Is it missing patches?" Then: "Change it to count missing patches, then broken down by 'x on servers, x on devices'"; "Change Overdue and the graph as well."

Then, the final names (these replace the earlier ones): "To be really clear let's rename the top tiles. Missing fixes - Assets with missing patches. Overdue - Overdue Patches. Known exploited - Assets with known exploits. Servers behind and devices behind now seems duplicate so should go unless I've missed something?"

## What's wrong
The Missing fixes tile, the Overdue tile and the graph each add two different things:

- **Servers: 28,459 on 21 servers (5,552 overdue).** One per vulnerability per server (and per affected package on Linux), from `server_missing_fixes`. One patch closes many: MPWXDATAWH shows 761, and every one of its rows among the 50 worst is closed by KB5133464 or KB5143584.
- **Devices: 4,060 on 1,123 devices (429 overdue).** One per patch per device, as its worst source lists them. Already patches.

## Fix
### What one patch is
1. **On a server, an update someone would install:**
   - **Windows:** one per update (KB), or per fixed build where there's no KB. Where a later cumulative update includes an earlier one for the same product, count only the later. SQL Server and Exchange updates count separately from Windows'.
   - **Linux:** one per installed package needing an update, at the newest version, however many vulnerabilities or versions it covers.
   - One not released yet isn't a missing patch, as now.
2. **On a device:** as now.
3. The same patch missing on five machines counts five, as devices already do.
4. A server patch takes the **worst severity** of the vulnerabilities it closes, and is **overdue if any of them is overdue** by the fix-by targets. That includes ones an earlier update it replaces would have closed, so a new cumulative update never resets the clock.

### The tiles: three, in this order
5. **Assets with missing patches** (was Missing fixes): a count of assets, "x servers · x devices" under it. Servers count as technology assets, as the list it opens does; an asset with several servers counts once.
6. **Overdue patches** (was Overdue): a count of patches. Under it, how many and on how many machines: "x on N servers · x on N devices".
7. **Assets with known exploits**: COM-2778.
8. **Servers Behind and Devices Behind go.** What only they said, how many machines have something overdue, moves into Overdue patches' subtext (point 6). Use their rules for those machine counts, so each equals the list it opens.
9. Each part opens its list already filtered, as now.

### The graph
10. **Missing patches over time** counts patches each day, by severity.
11. **The change of counting is marked on it.** Kept server days can't be converted, as only totals were kept, so the line drops on the day this goes live. Mark that day and say in the note that server figures before it were counted differently, so the drop isn't read as patching. Kept days are never rewritten. Each kept day needs to say how it was counted.
12. Polaris's Inventory figures give the same numbers, under the same names, and say when the counting changed.

Work the server counts out where they are judged or in the database, not by loading every row when the page opens (28,000 rows; see COM-2767).

**With COM-2777** (fill 26 Dec): that day's figures are in the old counting and belong before the mark, whichever task lands first.

## Done when
- The top row is exactly the three tiles above.
- Assets with missing patches equals the number of assets in the lists it opens. Overdue patches equals its server and device counts added, and its machine counts equal the lists they open.
- The machine counts are what Servers Behind and Devices Behind said before the change.
- The graph marks the day the counting changed, and no kept day's figures moved.
- Tests: a Windows server with many vulnerabilities closed by one KB has 1 patch; one missing an earlier and a later cumulative update has 1, overdue if the earlier one's vulnerabilities are; a Linux server with one package behind on several vulnerabilities and versions has 1, at the worst severity.
- On production, a Windows and a Linux server's counts are checked by hand against what their updaters offer.

Goes with COM-2778 (same tiles). On the chain: the figures are an API change, and marking how each day was counted needs a migration.