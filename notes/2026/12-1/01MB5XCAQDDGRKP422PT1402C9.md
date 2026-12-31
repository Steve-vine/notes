---
id: 01MB5XCAQDDGRKP422PT1402C9
created: 2026-12-31T11:22:20.269735Z
updated: 2026-12-31T11:31:36.42512Z
type: task
title: 'Inventory ▸ Overview: "Patching against targets" counts patches on servers and devices, not vulnerabilities; Inventory says "patch", never "fix"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2783
sprint: svc4rgm
blocked_by:
- 01MB5VMWFECB1GJNCMBMSYV7Q2
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Steve, 31 Dec 2026 (testing production):** "I've noticed you're using the word 'fix' how are you differenciating a fix from a patch?" Then: "Yes, log the wording change in sprint 147. Inventory should only be about assets and patches, drop fixes as it's ambiguous. Vulnerabilities are covered in it's own section."

On its scope: "I'll work through the other screens as we go, for now just focus on what I'm talking about."

Then: "Amend 'Patching against targets' so it actually shows patches for servers and devices, not vulnerabilities." And: "Also remove the subtitle - 'Of the missing fixes fixed in the last 90 days...'" And: "Change the line 'Waiting for a fix: 17 open vulnerabilities with no fix out yet, so neither on time nor late.' so it says patch not fix."

## The rule
- **Patch**: an update someone installs (a Windows KB, a Linux package update, a patch a device's source lists). Inventory's patching counts and lists these only.
- **"Fix"** isn't used for a patch or a vulnerability in Inventory. "Fix-by" stays, as the name of the deadline.
- **Vulnerabilities** belong in their own section.
- What one server patch is, its severity and when it's overdue is COM-2782's rule: never a second one. Where a screen's number counts vulnerabilities, changing the word alone would be wrong: it must count patches too.

## Scope
**Only the screens listed here, added as Steve goes through them.** The Overview's tiles and graph are COM-2778 and COM-2782.

### 1. Overview ▸ Patching against targets
**What's wrong:** on servers it counts one per vulnerability, on devices one per patch, and adds them. One Windows update that closes hundreds of vulnerabilities counts hundreds of times, so it swamps the on-time share. On production, 31 Dec: Critical 1,270 of 3,288 on time (servers 360 of 572, devices 910 of 2,716); High 3,772 of 4,897 (servers 3,705 of 4,807, devices 67 of 90).

**Change (`TargetsPanel.tsx`, `core/fixed_patches.py`, `core/inventory_figures.py` `targets`):**
1. A server patch counts once per server, under its worst severity's row, as COM-2782 rates it.
2. It is **patched** when a later read no longer finds the server missing it, and **on time** if nothing it closed was past its deadline by then. Its days run from the earliest of what it closed. Installing a cumulative update that also covers an older missing one is one patch, with the older one's clock. As now, a server that has gone or isn't read again isn't patched.
3. Devices stay as they are.
4. Overdue now counts overdue patches. Its rows add up to the Overdue patches tile, servers and devices each, and open the same lists.
5. Wording: "Patched on time", "Average days to patch", "Nothing patched in this period", "N server patches".
6. The **subtitle goes, all of it** ("Of the missing fixes fixed in the last 90 days… On-time figures from 17 Dec 2026."). Nothing replaces it.
7. The line under the table **stays, saying patch**: "Waiting for a patch: 17 open vulnerabilities with no patch out yet, so neither on time nor late." Same count and link as now: it counts vulnerabilities because there is no patch to count yet.
8. The "Not checked yet" line stays, saying "missing patches".
9. Polaris's answer gives the same numbers and words.

**Past results (from 17 Dec):** each record in `inventory_fixed_patches` names its CVE, KB, advisory and package in `fix`, with the machine, time, severity and clock start. So past server records can probably be regrouped: same machine and read, same KB or package, and COM-2782's rule for cumulative updates. Check on real production data first, and keep the original records until Steve has checked the panel. If some can't be regrouped, say how many before deciding anything. **Changing production's records needs Steve's approval.**

## Done when
- Patching against targets counts patches on servers and devices, for every day it covers.
- Its overdue figures add up to the Overdue patches tile.
- The table follows straight after the panel's title: no subtitle.
- The panel never says "fix" (except "fix-by"), and says "vulnerabilities" only in the Waiting for a patch line.
- Tests: one Windows update closing many vulnerabilities on a server counts as one patched; it's late if any of them was; two cumulative updates caught up in one install count as one, on the older one's clock; a Linux package closing several counts as one.

After COM-2782, which it builds on. On the chain: an API change, and may need a migration.