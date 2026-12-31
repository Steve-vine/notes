---
id: 01MB5XCAQDDGRKP422PT1402C9
created: 2026-12-31T11:22:20.269735Z
updated: 2026-12-31T12:02:20.237181Z
type: task
title: 'Inventory ▸ Overview: "Patching against targets" shows this calendar month, counts patches not vulnerabilities, and each row opens only its own assets; Inventory says "patch", never "fix"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2783
sprint: svc4rgm
blocked_by:
- 01MB5VMWFECB1GJNCMBMSYV7Q2
comments:
- id: 01MB5ZNJEDWQD6440S1A75BMRQ
  author: Steve Vine
  at: 2026-12-31T12:02:20.236969Z
  text: 'The open question is answered. Steve, 31 Dec: "Always start from the release date." The change is COM-2785, which comes first; ignore "Until he answers, keep today''s rule". On time, average days and Overdue now all run from the release date for server patches, and a cumulative update from the earliest release date of what it closes. Add its re-judging of the go-live month''s records to the regrouping here.'
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Steve, 31 Dec 2026 (testing production):** "I've noticed you're using the word 'fix' how are you differenciating a fix from a patch?" Then: "Yes, log the wording change in sprint 147. Inventory should only be about assets and patches, drop fixes as it's ambiguous. Vulnerabilities are covered in it's own section."

On its scope: "I'll work through the other screens as we go, for now just focus on what I'm talking about."

Then: "Amend 'Patching against targets' so it actually shows patches for servers and devices, not vulnerabilities." And: "Also remove the subtitle - 'Of the missing fixes fixed in the last 90 days...'" And: "Change the line 'Waiting for a fix: 17 open vulnerabilities with no fix out yet, so neither on time nor late.' so it says patch not fix."

Then, once AST-177 was set to internet-facing: "That category on overview now shows '1 server fix · oldest 21 days' - Clearly this should say patch but I think we've already logged that. If I click on it though I get the list of 11 assets."

Then, on the period: "Changing the range in the Missing patches over time graph doesn't change Patching against targets and it shouldn't. The patching against targets should just show the current calendar month. Patches should count towards the monthly total at the point at which they close, so a critical patch closed on the 1st of the month that's been available for 90 days would count as failed."

## The rule
- **Patch**: an update someone installs (a Windows KB, a Linux package update, a patch a device's source lists). Inventory's patching counts and lists these only.
- **"Fix"** isn't used for a patch or a vulnerability in Inventory. "Fix-by" stays, as the name of the deadline.
- **Vulnerabilities** belong in their own section.
- What one server patch is, its severity and when it's overdue is COM-2782's rule: never a second one. Where a screen's number counts vulnerabilities, changing the word alone would be wrong: it must count patches too.

## Scope
**Only the screens listed here, added as Steve goes through them.** The Overview's tiles and graph are COM-2778 and COM-2782.

### 1. Overview ▸ Patching against targets
**What's wrong:**
- On servers it counts one per vulnerability, on devices one per patch, and adds them. One Windows update that closes hundreds of vulnerabilities counts hundreds of times, so it swamps the on-time share. On production, 31 Dec: Critical 1,270 of 3,288 on time (servers 360 of 572, devices 910 of 2,716); High 3,772 of 4,897 (servers 3,705 of 4,807, devices 67 of 90).
- Every row's Overdue now opens the same list. "Critical, known exploited, internet-facing" says 1, for AST-177, and opens all 11 assets with anything overdue: `Overdue` in `TargetsPanel.tsx` uses `serversLink('behind')` and `devicesLink('patches_overdue')` whatever the row.
- Its period is the graph's range (`OverviewTab.tsx` passes one `rangeDays(range)` to both). It looks unconnected on production only because every record dates from 17 Dec, inside every range. From mid-January, 30 days would start to differ from 90.

**Period:**
1. **On time and average days cover the current calendar month**, from the 1st to now, in Compass's time zone. The graph's range never changes them. The panel says which month, e.g. "Patching against targets · December 2026".
2. **A patch counts in the month it closes**, whenever it was released, and passes or fails then. A critical patch closed on the 1st after being out for 90 days counts in that month, as failed.
3. A patch still missing isn't in the month's total until it closes. It shows under Overdue now, which stays as things stand today.
4. On the 1st the figures start again. A row with nothing closed says "Nothing patched this month".
5. **The "On time by month" column goes**, as the panel is this month only (assumption, told to Steve). The records of earlier months are kept.

**Counting and wording (`TargetsPanel.tsx`, `core/fixed_patches.py`, `core/inventory_figures.py` `targets`):**
6. A server patch counts once per server, under its worst severity's row, as COM-2782 rates it. One that closes a critical known exploit on an internet-facing server counts under that row only.
7. It is **patched** when a later read no longer finds the server missing it, and **on time** if nothing it closed was past its deadline by then. Its days run from the earliest of what it closed. Installing a cumulative update that also covers an older missing one is one patch, with the older one's clock. As now, a server that has gone or isn't read again isn't patched.
8. Devices are already counted by patch: only the period changes.
9. Overdue now counts overdue patches. Its rows add up to the Overdue patches tile, servers and devices each.
10. **Each row's Overdue now opens only the assets, or devices, with an overdue patch in that row.** The Technology and Devices lists gain a filter for it, by the panel's own rule, shown on the list and clearable. An asset with overdue patches in two rows is in both lists.
11. Wording: "Patched on time", "Average days to patch", "1 server patch", "N device patches".
12. The **subtitle goes, all of it** ("Of the missing fixes fixed in the last 90 days… On-time figures from 17 Dec 2026."). Nothing replaces it.
13. The line under the table **stays, saying patch**: "Waiting for a patch: 17 open vulnerabilities with no patch out yet, so neither on time nor late." Same count and link as now: it counts vulnerabilities because there is no patch to count yet.
14. The "Not checked yet" line stays, saying "missing patches".
15. Polaris's answer gives the same month, numbers and words.

**Open question for Steve: when a server patch's clock starts.** Today it starts on the later of its release and the day Compass first saw the server missing it (`fixed_patches.server_start`; COM-2403). So a critical patch released 90 days ago, but first seen missing 5 days ago, counts as on time. "Available for 90 days" would read as failed. Until he answers, keep today's rule. If it changes, it changes for every deadline that reads it, Overdue included, not this panel alone.

**Past results (from 17 Dec):** each record in `inventory_fixed_patches` names its CVE, KB, advisory and package in `fix`, with the machine, time, severity and clock start. So past server records can probably be regrouped: same machine and read, same KB or package, and COM-2782's rule for cumulative updates. The panel itself needs only the month it goes live in; earlier ones are worth regrouping so the history is right. Check on real production data first, and keep the original records until Steve has checked the panel. If some can't be regrouped, say how many before deciding anything. **Changing production's records needs Steve's approval.**

## Done when
- The panel covers the current calendar month, names it, and doesn't change with the graph's range.
- It counts patches on servers and devices.
- Its overdue figures add up to the Overdue patches tile.
- Each row opens exactly the assets or devices behind its number. On production, the internet-facing row opens AST-177 alone, if that's still the only one.
- The table follows straight after the panel's title: no subtitle.
- The panel never says "fix" (except "fix-by"), and says "vulnerabilities" only in the Waiting for a patch line.
- Tests: a critical patch overdue since an earlier month and closed on the 1st counts in the new month as failed; one closed on the last day of the month before doesn't count; one still missing isn't in the total; one Windows update closing many vulnerabilities on a server counts as one patched; it's late if any of them was; two cumulative updates caught up in one install count as one, on the older one's clock; a Linux package closing several counts as one; two rows with different overdue assets open different lists.

After COM-2782, which it builds on. On the chain: an API change, and may need a migration.