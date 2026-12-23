---
id: 01MAHFC2Y6Q0EP2NFPVCFGQQ6X
created: 2026-12-23T12:52:43.590795Z
updated: 2026-12-23T14:26:59.36629Z
type: task
title: 'Security Feed: for the 17 Dec Chromium fixes, Edge''s only fix is 156.0.4314.155 (the Extended Stable line), so Edge 159 machines look already fixed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2703
sprint: shmmcvn
comments:
- id: 01MAHMRP563K17Q49K2PCNETJW
  author: Steve Vine
  at: 2026-12-23T14:26:59.366078Z
  text: |-
    Built and merged: PR #2691, merge commit 67478bbe9 (23 Dec). It isn't on staging yet. Moved to Review.

    What Microsoft said: for the 17 Dec Chromium fixes, Microsoft's 22 Dec data gives Edge only one fixed build, 156.0.4314.155 (Extended Stable). Compass keeps every fixed build Microsoft lists, so nothing was dropped. Microsoft simply named no Stable 159 fix.

    What changes (for every product, not just Edge):
    - Compass now sees when a product is fixed line by line. Microsoft did that for Edge on 8 Dec, naming Stable 158 and Extended Stable 156 fixes together.
    - Older line only: when an advisory then names only an older line's fix, a machine on a newer line that was already out reads Possible, "no fix stated for this release line". Before, it read not affected. A line released after the advisory still counts as fixed.
    - Other line only: an Extended Stable machine that's up to date on its own line reads Possible, not Confirmed, against an advisory that names only Stable's fix. A machine behind its own line's fixes, or on a line nobody maintains any more, is judged as before.
    - Unchanged: where nothing shows a product is fixed line by line, as with Chrome, "before X" still means every version before X.
    - The benchmark has 7 new cases covering this.

    Test Company's Edge, measured read only on staging data (every Edge advisory against the newest Edge on each of 1,179 devices, before patch-tool cover and decisions):
    - Edge 159 (900 devices): 13 advisories move from not affected to Possible. These are the 17 Dec batch (10) plus three from 16 Dec. That's 11,700 device-advisory pairs.
    - Edge 157 and 158 (142 devices, Stable lines already replaced): 249 Nov and Dec advisories that named only Extended Stable move from not affected to Possible. That's 17,643 pairs.
    - Edge 151 and 153 (24 devices that were up to date on what was then Extended Stable): 975 Stable-only advisories from Aug to Oct move from Confirmed to Possible. That's 17,049 pairs.
    - Totals: Confirmed 724,892 → 707,843; Possible 112,719 → 159,695.

    Nothing stored needs correcting, and there's no deploy step. Findings follow on the first inference run after deploy, and the preview shows it as soon as it's worked out again.

    To look at after deploy: rerun Test Company's inference preview. The Edge line should show the 13 advisories as Possible on the 159 machines.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in the pre-UAT check on 23 Dec (staging 9fa84e54e), while checking COM-2700's advisories (read only, nothing saved).

**What happens**
- CVE-2026-155242 and CVE-2026-155252 are Chromium fixes Google released on 17 Dec in Chrome 159.0.8154.112. In the Security Feed, "Microsoft · Edge Chromium" reads "before 156.0.4314.155", fixed in 156.0.4314.155, from Microsoft's 22 Dec update. That is the only Edge fix shown. 156.0.4314.x is Edge's older Extended Stable line.
- Every Edge machine in Test Company runs 159.0.4402.55, .70 or .72. Compared as plain version numbers, 159 is "past" 156.0.4314.155, so these machines read as not affected. Edge 159 can't have had a fix that Chromium only shipped on 17 Dec.
- Compare an earlier advisory where Microsoft names both lines. CVE-2026-141685 reads "before 158.0.4370.61" and "before 156.0.4314.140", and Compass keeps both, as it should.
- The other 17 Dec items in the Feed (CVE-2026-155242 to -155257, each "prior to 159.0.8154.112") probably look the same.

**Why it matters**
These are missed findings, not false ones. They are like the Chrome ranges in COM-2702, but the cause is different: here a fix for one Edge line is applied to another line. Under ADR 0203 §4, the release line must agree before a fix counts. Where Microsoft names no fix for Edge 159, Edge 159 should be Possible ("no fix stated for this release line"), never "not affected".

**Done when**
- It's established whether Microsoft's 22 Dec data names an Edge 159 (Stable) fix that Compass drops, or names only the Extended Stable build.
- A fix given for one Edge release line is only compared with machines on that line. A machine on a line with no stated fix is Possible with its reason.
- A benchmark case covers it (ADR 0203 §10).
- Test Company's inference preview is worked out again, and the Edge line's figures before and after go in the PR.