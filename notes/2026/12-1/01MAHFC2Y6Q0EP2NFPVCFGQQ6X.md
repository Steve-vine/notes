---
id: 01MAHFC2Y6Q0EP2NFPVCFGQQ6X
created: 2026-12-23T12:52:43.590795Z
updated: 2026-12-23T13:30:23.052496Z
type: task
title: 'Security Feed: for the 17 Dec Chromium fixes, Edge''s only fix is 156.0.4314.155 (the Extended Stable line), so Edge 159 machines look already fixed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2703
sprint: shmmcvn
assignee: steve
label:
- bug
priority: medium
task_status: active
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