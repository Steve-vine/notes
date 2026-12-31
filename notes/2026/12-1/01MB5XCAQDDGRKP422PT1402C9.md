---
id: 01MB5XCAQDDGRKP422PT1402C9
created: 2026-12-31T11:22:20.269735Z
updated: 2026-12-31T14:32:50.446771Z
type: task
title: 'Inventory ▸ Overview: "Patching against targets" shows this calendar month, counts patches not vulnerabilities, with Available patches and Overdue patches columns that open their own lists; Inventory says "patch", never "fix"'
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
- id: 01MB60727T2RPNDC516YVHKNBG
  author: Steve Vine
  at: 2026-12-31T12:11:53.466248Z
  text: COM-2786 (the Patching SLA by month graph) shows every past month, so regroup and re-judge from release dates every record since 17 Dec 2026, not only the go-live month's. This covers COM-2785's records too. Still needs Steve's approval before production's records change.
- id: 01MB64J43CEYCY4RCJ3VTSTGCA
  author: Steve Vine
  at: 2026-12-31T13:27:50.124295Z
  text: |-
    Built, PR #2761. Patching against targets names its month. On time and average days cover patches closed this calendar month; Available and Overdue are as things stand now, servers and devices apart, and each number opens its own list. The graph's range no longer changes it.

    One install is one patch however many vulnerabilities it closed, on the earliest release's clock, late if any of it was. It only counts if something was installed: entries that disappear because an advisory changed don't count.

    Past records: production's 6,440 one-per-vulnerability server records become 102 patches (critical 26, 24 on time; high 68 and medium 8, all on time). 699 of them went with nothing installed. None is impossible to place. 88 from 31 December need that evening's backup. Originals are kept. Not run on production.
- id: 01MB68950E42EGFG7VXSP8NBWY
  author: Steve Vine
  at: 2026-12-31T14:32:50.446541Z
  text: |-
    Pre-UAT on staging 33cd8ebda, 31 Dec, E2E Test Company: Passed.
    - "Patching against targets · December 2026", the five columns, no subtitle. "fix" appears nowhere on the page.
    - Changing the graph's range from 90 to 30 days changes nothing in the table. Servers, Devices and All each show only their side.
    - Every number I opened listed its own machines: Overdue Critical 3 assets, Overdue High 2, and devices LT-06 (Critical) and LT-18, LT-20 (High).
    - December's on-time figures here still include staging's old one-per-vulnerability records, which can't be regrouped without backups. Production's can.
    Screenshots: ~/compass-uat/sprint-147/COM-2783/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 31 Dec 2026 (testing production):** "I've noticed you're using the word 'fix' how are you differenciating a fix from a patch?" Then: "Yes, log the wording change in sprint 147. Inventory should only be about assets and patches, drop fixes as it's ambiguous. Vulnerabilities are covered in it's own section."

On its scope: "I'll work through the other screens as we go, for now just focus on what I'm talking about."

Then: "Amend 'Patching against targets' so it actually shows patches for servers and devices, not vulnerabilities." And: "Also remove the subtitle - 'Of the missing fixes fixed in the last 90 days...'" And: "Change the line 'Waiting for a fix: 17 open vulnerabilities with no fix out yet, so neither on time nor late.' so it says patch not fix."

Then, once AST-177 was set to internet-facing: "That category on overview now shows '1 server fix · oldest 21 days' - Clearly this should say patch but I think we've already logged that. If I click on it though I get the list of 11 assets."

Then, on the period: "Changing the range in the Missing patches over time graph doesn't change Patching against targets and it shouldn't. The patching against targets should just show the current calendar month. Patches should count towards the monthly total at the point at which they close, so a critical patch closed on the 1st of the month that's been available for 90 days would count as failed." And on a server patch's clock: "Always start from the release date." (COM-2785)

Then, on the columns: "Remove the 'Overdue now' column and replace it with 2 new columns. - Available patches (This should show the total number of available patches for each SLA, "Servers:xx Devices:xx") - Overdue Patches (This should show the subset of those patches that are now open past their SLA, same format)"

## The rule
- **Patch**: an update someone installs (a Windows KB, a Linux package update, a patch a device's source lists). Inventory's patching counts and lists these only.
- **"Fix"** isn't used for a patch or a vulnerability in Inventory. "Fix-by" stays, as the name of the deadline.
- **Vulnerabilities** belong in their own section.
- What one server patch is and its severity is COM-2782's rule, and its deadline is COM-2785's: never a second one. Where a screen's number counts vulnerabilities, changing the word alone would be wrong: it must count patches too.

## Scope
**Only the screens listed here, added as Steve goes through them.** The Overview's tiles and graph are COM-2778 and COM-2782.

### 1. Overview ▸ Patching against targets
**What's wrong:**
- On servers it counts one per vulnerability, on devices one per patch, and adds them. One Windows update that closes hundreds of vulnerabilities counts hundreds of times, so it swamps the on-time share. On production, 31 Dec: Critical 1,270 of 3,288 on time (servers 360 of 572, devices 910 of 2,716); High 3,772 of 4,897 (servers 3,705 of 4,807, devices 67 of 90).
- Every row's Overdue now opens the same list. "Critical, known exploited, internet-facing" says 1, for AST-177, and opens all 11 assets with anything overdue: `Overdue` in `TargetsPanel.tsx` uses `serversLink('behind')` and `devicesLink('patches_overdue')` whatever the row.
- Its period is the graph's range (`OverviewTab.tsx` passes one `rangeDays(range)` to both). It looks unconnected on production only because every record dates from 17 Dec, inside every range. From mid-January, 30 days would start to differ from 90.

**The columns, in order:** Target · Patched on time · Average days to patch · Available patches · Overdue patches.

**This month (Patched on time, Average days to patch):**
1. They cover the current calendar month, from the 1st to now, in Compass's time zone. The graph's range never changes them. The panel says which month, e.g. "Patching against targets · December 2026".
2. **A patch counts in the month it closes**, whenever it was released, and passes or fails then. A critical patch closed on the 1st after being out for 90 days counts in that month, as failed.
3. A patch still missing isn't in the month's total until it closes.
4. On the 1st the figures start again. A row with nothing closed says "Nothing patched this month".
5. **The "On time by month" column goes**, as the panel is this month only (assumption, told to Steve). The records of earlier months are kept.

**As things stand now (Available patches, Overdue patches), replacing Overdue now:**
6. **Available patches**: every patch released but not yet installed, under its target's row, whether on time or late, whenever it was released. "Servers: 12 Devices: 340".
7. **Overdue patches**: those of them past their deadline today, in the same format. Never more than Available patches.
8. The internet-facing row says servers only, as a device is never internet-facing. None is 0. The Servers / Devices / All choice shows only the chosen side.
9. **"oldest N days" goes** with the old column (told to Steve).
10. **Each number opens exactly its own list**: the assets, or devices, with an available (or overdue) patch in that row. The Technology and Devices lists gain a filter for it, by the panel's own rule, shown on the list and clearable. An asset with patches in two rows is in both lists. The number counts patches and the list shows machines, so they can differ.
11. The Overdue patches column adds up to the Overdue patches tile, servers and devices each. Available patches leaves out patches with no target, such as those with no severity, so it can be below all the missing patches.

**Counting and wording (`TargetsPanel.tsx`, `core/fixed_patches.py`, `core/inventory_figures.py` `targets`):**
12. A server patch counts once per server, under its worst severity's row, as COM-2782 rates it. One that closes a critical known exploit on an internet-facing server counts under that row only.
13. It is **patched** when a later read no longer finds the server missing it, and **on time** if nothing it closed was past its deadline by then. Its days run from the earliest release date of what it closed. Installing a cumulative update that also covers an older missing one is one patch, with the older one's clock. As now, a server that has gone or isn't read again isn't patched.
14. Devices are already counted by patch.
15. The **subtitle goes, all of it** ("Of the missing fixes fixed in the last 90 days… On-time figures from 17 Dec 2026."). Nothing replaces it.
16. The line under the table **stays, saying patch**: "Waiting for a patch: 17 open vulnerabilities with no patch out yet, so neither on time nor late." Same count and link as now: it counts vulnerabilities because there is no patch to count yet. They aren't in Available patches.
17. The "Not checked yet" line stays, saying "missing patches".
18. Polaris's answer gives the same month, numbers and words.

**Past results (from 17 Dec):** each record in `inventory_fixed_patches` names its CVE, KB, advisory and package in `fix`, with the machine, time, severity and clock start. So past server records can probably be regrouped: same machine and read, same KB or package, and COM-2782's rule for cumulative updates. The panel itself needs only the month it goes live in, which is also re-judged from release dates (COM-2785); earlier ones are worth regrouping so the history is right. Check on real production data first, and keep the original records until Steve has checked the panel. If some can't be regrouped, say how many before deciding anything. **Changing production's records needs Steve's approval.**

## Done when
- The columns are exactly the five above.
- The on-time figures cover the current calendar month, the panel names it, and the graph's range changes nothing here.
- It counts patches on servers and devices.
- Every row's Overdue patches is part of its Available patches, and the column adds up to the Overdue patches tile.
- Each number opens exactly the assets or devices behind it. On production, the internet-facing row's overdue opens AST-177 alone, if that's still the only one.
- The table follows straight after the panel's title: no subtitle.
- The panel never says "fix" (except "fix-by"), and says "vulnerabilities" only in the Waiting for a patch line.
- Tests: a critical patch overdue since an earlier month and closed on the 1st counts in the new month as failed; one closed on the last day of the month before doesn't count; one still missing isn't in the month's total but is in Available patches, and in Overdue patches once past its deadline; one Windows update closing many vulnerabilities on a server counts as one; it's late if any of them was; two cumulative updates caught up in one install count as one, on the older one's clock; a Linux package closing several counts as one; two rows with different assets open different lists.

After COM-2785 and COM-2782, which it builds on. On the chain: an API change, and may need a migration.