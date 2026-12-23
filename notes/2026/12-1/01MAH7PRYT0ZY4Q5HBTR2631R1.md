---
id: 01MAH7PRYT0ZY4Q5HBTR2631R1
created: 2026-12-23T10:38:45.210816Z
updated: 2026-12-23T12:07:29.540364Z
type: task
title: 'Raise inferred findings: Edge counts Chrome''s advisories as Confirmed on every Edge machine, even fixes Edge has long had (1.14 million of Test Company''s 1.58 million)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2700
sprint: shmmcvn
comments:
- id: 01MAHCS5GEW1GJFAJ0NPPAECZ6
  author: Steve Vine
  at: 2026-12-23T12:07:26.478561Z
  text: |-
    Built and merged: PR #2688 (main 9fa84e54e). Not deployed.

    The cause
    Edge was never judged by Chrome's versions. I checked staging (read only): no learned name joins Edge and Chrome, and nothing in the map files Edge under Chrome. Two things made it look that way:
    1. A leftover second Edge version. Intune lists Edge at two or three versions on 835 of Test Company's 1,179 Edge machines: the one each machine runs, and one it replaced long ago (for example 159.0.4402.72 next to 152.0.4191.53). Compass judged every version listed, so the old one counted as Confirmed against every Edge fix Microsoft has released since. Microsoft does give Edge's own fixed builds, for about 4,700 advisories.
    2. The advisory line mixed Confirmed and Possible. CVE-2026-14037 is Confirmed for old Chrome (before 150) on a handful of machines and only Possible for Edge, because Microsoft gives no Edge versions for it. The line counted every machine under the strongest result anywhere, so it read "Confirmed on 1,179 machines".

    What changed
    - Edge and Chrome are marked in the shared software map as "one copy per machine": a newer version replaces the older one. When a machine is listed at several versions, only the newest is judged. A version that can't be compared is never assumed to be the older one. Products installed side by side, such as .NET runtimes, are unchanged.
    - Each advisory in the preview now says how many machines it's Confirmed on and how many it's only Possible on, for example "Confirmed on 12 machines and Possible on 1,167 more". The list is ranked by the Confirmed figure.
    - New benchmark cases: Edge is never filed under Chrome, and Chrome never under Edge. Edge past Microsoft's own Edge fix is not affected; Edge before it is Confirmed. Edge or Chrome listed at two versions is judged at the newest. Side-by-side .NET runtimes are each judged.

    Test Company's Edge line, before and after
    - Before (preview, 23 Dec 10:31): 1,138,106 Confirmed and 1,374 Known exploited, on 1,179 machines.
    - After (my estimate from staging's data; the preview needs working out again after deploy): about 327,000 Confirmed, on about 580 machines. Edge 159.0.4402.72 (the newest) gets none. What's left comes from machines behind on Edge, judged against Microsoft's own Edge fixes: 159.0.4402.55 is behind the 16 Dec fixes (221 advisories), and 158.0.4370.61 is behind 461. Edge's Possible stays at about 100,000: the 79 advisories where Microsoft gives no Edge version.
    - The Confirmed total should drop from about 1.58 million to about 0.75 million.

    Chrome sanity check: genuine
    Chrome's 395,800 is exactly Chrome's own published fixes compared with each machine's version. The 595 machines on 159.0.8154.113 get none. The count comes from machines on old Chrome: 151.0.7922.138 gets 2,598 each and 149.0.7827.201 gets 3,514 each. Nine machines list two Chrome versions; this change removes about 3,000 from those.

    Data steps for Steve: none. Nothing needs undoing on Products ▸ Product names.

    Found while checking (not fixed, separate from this task)
    For 201 Chrome advisories from 9–18 Dec, the Security Feed reads "prior to 159.0.8154.112" as "159.0.8154.112 to before 159.0.8154.112", a range nothing falls in. So Chrome 159.0.8154.108 isn't counted for them: these are missed findings, not false ones. A few Tanium products have the same shape. Worth its own task if you want it.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found in the pre-UAT check on 23 Dec (staging 3b575cf50), checking COM-2696's preview in Test Company (looked at only, nothing saved).

**What happens**
- On Vulnerabilities ▸ Settings, the "Raise inferred findings" preview says it would raise 1,575,963 Confirmed findings. Of those, 1,138,106 are "Microsoft · Edge on 1,179 machines (at 159.0.4402.72, 159.0.4402.55, 158.0.4370.61)". That's about 965 per machine. Chrome, on 462 machines at similar ages, comes to about 856 per machine.
- "Advisories on the most machines" leads with CVE-2026-14037, -14043, -14044, -14055 and -14056 (Chrome, Edge), each "Confirmed on 1,179 machines". That's every Edge machine.
- CVE-2026-14037 in the Security Feed: Chrome is affected before 150.0.7871.47 (June 2026). For "Microsoft · Edge Chromium", Microsoft gives no versions at all (affected and fixed are empty; its fix is "Release Notes"). Edge 158–159 is built on Chromium after 150, so it should not be affected. Yet it's Confirmed on all of them.
- E2E Test Company shows the same thing on a small scale: its one Edge machine (158.0.4370.45) gets 554 Confirmed, and CVE-2026-14037 is "Confirmed on 28 machines".

**Why it matters**
Under ADR 0203 §4, Confirmed needs the product, the release line and the version to agree, and "Can't compare" is never a guess. An advisory with no Edge versions can at most be Possible for Edge. Another cause would be judging Edge's version against Chrome's fixed version, which uses different build numbers (Edge 159.0.4402 against Chrome 159.0.8154). Either way, about 72% of what switching inference on would raise in Test Company looks false. That is the decision Steve has to make for this release.

**Done when**
- The cause is found and stated.
- An Edge machine is Confirmed only by an advisory that gives Edge's own versions (or a mapping from Edge's version to the Chromium version it carries, kept as a rule). Otherwise it's Possible with its reason, or not affected where Edge's version is clearly past the fix.
- A benchmark case guards it (ADR 0203 §10).
- The Test Company preview is worked out again, and its Edge line is stated in the PR before and after.

Screenshot: ~/compass-uat/sprint-144/COM-2696/01-test-company-preview-figures.png