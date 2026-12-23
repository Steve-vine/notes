---
id: 01MAH7PRYT0ZY4Q5HBTR2631R1
created: 2026-12-23T10:38:45.210816Z
updated: 2026-12-23T11:14:17.66787Z
type: task
title: 'Raise inferred findings: Edge counts Chrome''s advisories as Confirmed on every Edge machine, even fixes Edge has long had (1.14 million of Test Company''s 1.58 million)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2700
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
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