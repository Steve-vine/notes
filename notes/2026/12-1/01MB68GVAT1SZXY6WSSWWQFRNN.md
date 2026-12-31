---
id: 01MB68GVAT1SZXY6WSSWWQFRNN
created: 2026-12-31T14:37:02.682462Z
updated: 2026-12-31T18:30:36.927705Z
type: task
title: 'Inventory ▸ Technology: split the Vulnerabilities column in two, Vulnerabilities and Missing patches'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2790
sprint: svc4rgm
comments:
- id: 01MB6HM0YT8K4VG2K12CNCRHSH
  author: Steve Vine
  at: 2026-12-31T17:16:03.930231Z
  text: |-
    Steve's decisions, 31 Dec:
    1. Missing patches that only Automox or Azure report (e.g. .NET updates on MPWXSQLVM1, everything on MPAZSQLVM4 and MPUSVeeamBR) count everywhere: the new column, the asset's Patching tab and the Overview, so all three agree. Past days stay as they are.
    2. Each register entry counts in exactly one column. A vulnerability known only from a missing patch isn't counted separately: the patch covers it. This replaces point 2 of the fix and its "Done when". The Vulnerabilities number equals the list it opens, which leaves out the missing patches.
- id: 01MB6NWH2JGBZPR9KQZJAN5CGF
  author: Steve Vine
  at: 2026-12-31T18:30:36.882724Z
  text: |-
    Pre-UAT on staging 7a2c35a22, 31 Dec: PASSED, with one cosmetic defect logged as COM-2793 (the window of what a patch closes is too narrow) and being fixed forward before release.

    As E2E Admin A in E2E Test Company:
    - Recorded a test "Update … (KB5139772)" on srv-rig-ubuntu and on an asset with no machine. Vulnerabilities stayed at 94 and 8; Missing patches went 13 → 14 and 0 → 1; the Overview's server patches went 28 → 30.
    - The column equals the Patching tab on all 43 systems, and together they equal the Overview (30).
    - The Vulnerabilities number equals the list it opens on four assets (94, 72, 659, 8), with "Leave out missing patches" on; switching it off lists the patch.
    - The pill opens Patching, and its hover lists every severity and the overdue ones. A patch's "26 vulnerabilities" opens them; the reported patch links to its own entry.
    - Test entries were marked logged in error, and the figures went back to what they were.

    Couldn't check on staging: real Automox and Azure patch entries. On production, look at MPAZSQLVM4 and MPUSVeeamBR, whose patches only a source reports. "Not checked" and "None missing" weren't on any staging asset; automated tests cover them. A closed reported patch is recorded by the nightly run, also covered by tests.

    The Overview's missing and overdue totals rise from the release; past days don't change.

    Screenshots: ~/compass-uat/sprint-147/COM-2790/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 31 Dec 2026 (testing production, Technology assets):** "The Vulnerability column contains the count of actual vulnerabilities on that asset (not fixes or pathes), correct?" Told that some entries are missing patches: "Break this out into 2 columns - Vulnerabilities (Settings/unsupported software and software vulnerabilities) and Missing patches."

## What's wrong
The column counts every open entry in the Vulnerabilities register for the asset (`inventory_reads.open_vulnerabilities`), at its worst severity. Azure and the Automox feed report by patch, so a missing patch is an entry of its own.

On production, 31 Dec, MPWXSQLVM1 has 1,002 open, 70 of them critical:
- 163 are settings or unsupported software.
- At least 3 are missing patches, all critical: VUL-33716 (KB5139772), VUL-33811 (KB5136060, covering 109 CVEs) and VUL-47065 (KB5143582).
- **Double counting:** CVE-2026-133381 is VUL-39202 on its own, and inside VUL-33811 too.
- **The opposite also happens:** searching that server for CVE-2026-142748 finds only the patch entries VUL-33716 and VUL-47065, none of its own. Leaving patch entries out would lose it.

## Fix
### Vulnerabilities column
1. Counts settings, unsupported software and software vulnerabilities. **A missing patch is never counted as one.**
2. A vulnerability counts **once per asset**. One known only from the patch that closes it still counts, once, at its own severity. (Assumption, told to Steve.)
3. Otherwise as now: the worst severity and how many of it, every severity on hover, open entries only, "Possible" ones left out.
4. It opens the vulnerabilities behind the number.

### Missing patches column
5. Next to Vulnerabilities, in the same style: the worst severity and how many patches of it, every severity on hover. (Style is an assumption, told to Steve.)
6. **COM-2782's rule for what one patch is and its severity**, so it agrees with the Overview. It opens the asset's Patching tab.
7. An asset Compass can't check for patches says so on hover, and never shows 0. Checked with none missing is different from not checked.
8. Sorts and can be hidden like the other columns. Who can see each column follows who can see what it opens.

The columns' filter and sort use the same rules as their numbers. Polaris's asset list gives both.

## Settle before building
- **Assets whose patches only Azure or a feed reports**, not the server agent: COM-2782's count may not include them, so moving their patch entries out would hide them from both columns. List those on production. If there are any, ask Steve whether those patches should count in Missing patches, and so on the Overview.
- **The number must match the list it opens.** The register still holds the patch entries. If matching needs the Vulnerabilities register or its totals to change, ask Steve first: he is going through Inventory now and hasn't got to that section.
- Tell a patch entry from what the record holds or the feed's configuration, never by a service's name (ADR 0147 §9).

## Done when
- MPWXSQLVM1's three patch entries aren't counted in Vulnerabilities, CVE-2026-133381 counts once and CVE-2026-142748 still counts.
- Its Missing patches equals its Patching tab and its share of the Overview.
- Each number equals the list it opens.
- No asset loses a patch or a vulnerability from both columns.
- Tests: a vulnerability with its own entry and inside a patch counts once; one only inside a patch counts once; two patches closing the same one count it once; an unchecked asset doesn't read 0.

After COM-2782. Not in a sprint yet (backlog, Steve). On the chain: an API change.