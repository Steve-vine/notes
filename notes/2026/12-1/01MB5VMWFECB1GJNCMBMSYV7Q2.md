---
id: 01MB5VMWFECB1GJNCMBMSYV7Q2
created: 2026-12-31T10:52:03.438375Z
updated: 2026-12-31T14:32:46.943591Z
type: task
title: 'Inventory ▸ Overview: "Assets with missing patches" and "Overdue patches" replace Missing fixes and Overdue, the Behind tiles go, and "Missing patches over time" counts patches, past days included'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2782
sprint: svc4rgm
blocked_by:
- 01MB5ZNB9B8EN151EH58NKHQZN
comments:
- id: 01MB5XBTGEA49T353VGE7R6D42
  author: Steve Vine
  at: 2026-12-31T11:22:03.661862Z
  text: 'Clarifying points 6 and 8: on Overdue patches, "N servers" counts technology assets, the same way Assets with missing patches does, so it equals the list it opens. That is what Servers Behind''s own subtext said ("On N technology assets"), not its headline number, which counted servers and can be higher when one asset holds several. "N devices" is what Devices Behind said. Where "Done when" says the machine counts match the Behind tiles, read it this way.'
- id: 01MB64J1DVXM5KJR8ESQ4R14CX
  author: Steve Vine
  at: 2026-12-31T13:27:47.387433Z
  text: |-
    Built, PR #2759. The Overview's tiles and graph count patches, and how many assets and devices are missing them, instead of one per vulnerability per server. Each number opens its own list; Devices has a new Missing patches filter.

    Past days: a recount tool reads the nightly backups and rewrites each past day in patches, keeping the original figures beside them. A preview on production's backups (nothing changed there) gives, for servers: 17 Dec 8,154 → 33; 21 Dec 5,561 → 22; 24 Dec 37,850 → 37; 30 Dec 30,514 → 39. Overdue on 30 Dec 5,552 → 14. Every day from 17 to 30 December can be recounted. Production is changed only after the release and after Steve has seen the figures.
- id: 01MB6891JZCN4FNRHGC7BVEFRZ
  author: Steve Vine
  at: 2026-12-31T14:32:46.943376Z
  text: |-
    Pre-UAT on staging 33cd8ebda, 31 Dec, E2E Test Company: one defect, now COM-2789; the rest Passed.
    - Exactly three tiles. Assets with missing patches 11 = 3 servers + 8 devices, and its lists hold 3 and 8. Overdue patches 19 = 16 + 3, equal to the table's Overdue column.
    - Failed: "3 on 2 devices" should be 3 devices. Fixed forward in COM-2789.
    - Staging has no database backups, so its days from 17 to 30 December can't be recounted: they keep their old one-per-vulnerability figures and the graph drops to patches on 31 December. Production's days can all be recounted.
    Screenshots: ~/compass-uat/sprint-147/COM-2782/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 31 Dec 2026 (testing production):** "What does 'Missing fixes' actually show? Is it missing patches?" Then: "Change it to count missing patches, then broken down by 'x on servers, x on devices'"; "Change Overdue and the graph as well."

Then, the final names: "To be really clear let's rename the top tiles. Missing fixes - Assets with missing patches. Overdue - Overdue Patches. Known exploited - Assets with known exploits. Servers behind and devices behind now seems duplicate so should go unless I've missed something?"

Then, the graph: "Missing patches over time stays the same title but shows the patches rather than fixes/vulnerabilities. Can this be done for the retrospective counts?" (Yes: see The past days.)

**Time limit: read the past days out of the backups before about 17 January 2027**, when the oldest one needed expires.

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
6. **Overdue patches** (was Overdue): a count of patches. Under it, how many and on how many machines: "x on N servers · x on N devices". N servers counts technology assets too, as Servers Behind's subtext did.
7. **Assets with known exploits**: COM-2778.
8. **Servers Behind and Devices Behind go.** What only they said, how many machines have something overdue, is now in Overdue patches' subtext. Use their rules for it.
9. Each part opens its list already filtered, as now.

### The graph
10. **Missing patches over time** keeps its title and counts patches each day, by severity, for every day it has. No mark or note about a change of counting, as every day is counted the same way.
11. Polaris's Inventory figures give the same numbers, under the same names.

Work the server counts out where they are judged or in the database, not by loading every row when the page opens (28,000 rows; see COM-2767).

### The past days
`inventory_patch_snapshots` kept only totals, so past server days can't be converted from it. Production's nightly backups can do it: one completed for every night from 16 to 31 Dec (checked 31 Dec), kept 30 days, and `server_missing_fixes` has held each row's KB, package, version and severity since before the graph began on 17 Dec.

12. For each day from 17 Dec to the day before release, restore that evening to a scratch database (the archive allows a point in time, so 23:50 UTC; otherwise the next 02:00 backup), and count its server patches with the same rule and code as the live count. `first_seen` arrived with migration 1038 (17 Dec), so check what overdue can use on the first day or two.
13. Replace only the **server** figures of those days. Device figures already count patches and don't change. Keep the old server figures somewhere until Steve has checked the graph.
14. **26 Dec (COM-2777)** is done in the same run: its device figures from the row COM-2777 describes, its server figures by this rule.
15. If the release is after 17 Jan, read the counts out before then and keep them until it.
16. If a day can't be read, leave it as a gap and say so. Never estimate it.

Scratch databases only: never over production's, no Compass app or worker started against them, and removed afterwards.

**Needs Steve's approval first:** the scratch restores in the production cluster (or wherever they run), and replacing the past days' figures in the production database.

## Done when
- The top row is exactly the three tiles above.
- Assets with missing patches equals the number of assets in the lists it opens. Overdue patches equals its server and device counts added, and its machine counts equal the lists they open.
- The graph counts patches on every day from 17 Dec, with no gap on 26 Dec and no jump on release day that patching doesn't explain. Every past day's device figures are unchanged.
- Tests: a Windows server with many vulnerabilities closed by one KB has 1 patch; one missing an earlier and a later cumulative update has 1, overdue if the earlier one's vulnerabilities are; a Linux server with one package behind on several vulnerabilities and versions has 1, at the worst severity.
- On production, a Windows and a Linux server's counts are checked by hand against what their updaters offer.

Goes with COM-2778 (same tiles) and COM-2777 (same restore). On the chain: the figures are an API change, and may need a migration.