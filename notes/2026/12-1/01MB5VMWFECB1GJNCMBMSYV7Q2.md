---
id: 01MB5VMWFECB1GJNCMBMSYV7Q2
created: 2026-12-31T10:52:03.438375Z
updated: 2026-12-31T11:01:22.886643Z
type: task
title: 'Inventory ▸ Overview: "Missing patches" (was "Missing fixes"), Overdue and "Missing patches over time" all count patches to install, x on servers, x on devices'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2782
sprint: svc4rgm
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Steve, 31 Dec 2026 (testing production):** "What does 'Missing fixes' actually show? Is it missing patches?" Then: "Change it to count missing patches, then broken down by 'x on servers, x on devices', call it 'Missing patches'." Then: "Change Overdue and the graph as well."

## What's wrong
The Missing fixes tile, the Overdue tile and the graph each add two different things:

- **Servers: 28,459 on 21 servers (5,552 overdue).** One per vulnerability per server (and per affected package on Linux), from `server_missing_fixes`. One patch closes many: MPWXDATAWH shows 761, and every one of its fixes among the 50 worst is closed by KB5133464 or KB5143584.
- **Devices: 4,060 on 1,123 devices (429 overdue).** One per patch per device, as its worst source lists them. Already patches.

## Fix
### What one patch is
1. **On a server, an update someone would install:**
   - **Windows:** one per update (KB), or per fixed build where there's no KB. Where a later cumulative update includes an earlier one for the same product, count only the later. SQL Server and Exchange updates count separately from Windows'.
   - **Linux:** one per installed package needing an update, at the newest fixed version, however many vulnerabilities or versions it covers.
   - A fix not released yet isn't a patch, as now.
2. **On a device:** as now.
3. The same patch missing on five machines counts five, as devices already do.
4. A server patch takes the **worst severity** of the vulnerabilities it closes, and is **overdue if any of them is overdue** by the fix-by targets. That includes ones an earlier update it replaces would have closed, so a new cumulative update never resets the clock.

### The screen
5. **Missing patches** (was Missing fixes): patches to install, with "x on servers · x on devices" under it, each opening its list as now.
6. **Overdue**: those of them that are overdue, split the same way, same links.
7. **Missing patches over time**: the same count each day, by severity. Its last point equals the tile.
8. **The change of counting is marked on the graph.** Kept server days can't be converted, as only totals were kept, so the line drops on the day this goes live. Mark that day and say in the note that server figures before it counted vulnerabilities, so the drop isn't read as patching. Kept days are never rewritten. Each kept day needs to say how it was counted.
9. Polaris's Inventory figures give the same numbers, under the same names, and say when the counting changed.

Work the server counts out where the fixes are judged or in the database, not by loading every fix when the page opens (28,000 rows; see COM-2767).

**Unchanged:** Servers Behind, Devices Behind, With known exploits (COM-2778), and the panels below the graph. "Patching against targets" keeps counting vulnerabilities on servers, so its "overdue now" won't equal the Overdue tile: its wording must make clear what it counts.

**With COM-2777** (fill 26 Dec): that day's figures are in the old counting and belong before the mark, whichever task lands first.

## Done when
- Missing patches and Overdue each equal their server and device counts added, and the graph's last point equals the tile.
- Servers Behind is the same before and after: a server has an overdue patch exactly when it had an overdue vulnerability.
- The graph marks the day the counting changed, and no kept day's figures moved.
- Tests: a Windows server with many vulnerabilities closed by one KB counts 1; one missing an earlier and a later cumulative update counts 1, and is overdue if the earlier one's vulnerabilities are; a Linux server with one package behind on several vulnerabilities and versions counts 1, at the worst severity.
- On production, a Windows and a Linux server's counts are checked by hand against what their updaters offer.

Goes with COM-2778 (same tiles). On the chain: the figures are an API change, and marking how each day was counted needs a migration.