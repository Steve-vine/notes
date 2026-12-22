---
id: 01MADMP8M1HVZ5KK1YGE2ESBXG
created: 2026-12-22T01:08:42.24154Z
updated: 2026-12-22T10:27:35.446979Z
type: task
title: The backend dependency scan can allow a no-fix advisory by ID, with a reason and a date to look again (Pillow ImageMath, GHSA-rr9w-vmjp-9cg9)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2685
sprint: shmmcvn
comments:
- id: 01MADMT7DN4J0HET5P49WM3KTF
  author: Steve Vine
  at: 2026-12-22T01:10:52.085291Z
  text: |-
    PR #2673 is open against main. It needs your decision: auto mode wouldn't let me set auto-merge on a change that loosens a security check, and that's the right call.

    What it does: the backend dependency scan now works like the frontend's.
    - An advisory with no fixed release can be allowed by its ID in app/backend/audit-allowlist.json, with a reason and a date to look again.
    - Past that date, or once a fix exists, the scan fails again. Every other advisory still fails.
    - One entry: the Pillow ImageMath advisory (GHSA-rr9w-vmjp-9cg9), allowed until 5 Jan 2027. Compass never uses ImageMath, and Pillow has no fix yet.

    Until this merges, or Pillow ships a fix, the dependency scan fails on every PR. That includes the end-of-route stack (#2669 to #2672).

    To go ahead: run `gh pr merge 2673 --auto --squash`, or tell me to.
- id: 01MAEK27QXX99WZ9563MATW4X7
  author: Steve Vine
  at: 2026-12-22T09:59:31.837782Z
  text: 'Steve approved merging this on 22 Dec. #2673 is merged. The Pillow advisory GHSA-rr9w-vmjp-9cg9 is allowed until 5 Jan 2027; after that date, or once Pillow ships a fix, the dependency check fails again and asks for the upgrade.'
- id: 01MAEMNKWPEDW02HDFF5C2909X
  author: Steve Vine
  at: 2026-12-22T10:27:35.446725Z
  text: 'Pre-UAT pass, 22 Dec (staging d8ad002dc): Couldn''t check: nothing on screen. This is a CI-only change. The evidence is that the dependency check has passed on PRs since #2673 merged (the end-of-route stack #2669–#2672 merged after it). Nothing for Steve to look at.'
assignee: steve
label:
- chore
priority: high
task_status: review
---
**Why**
On 22 Dec at 00:26 UTC, GitHub published GHSA-rr9w-vmjp-9cg9 (CVE-2026-137940) against Pillow up to and including 13.0.0: ImageMath integer division and modulo can trigger a hardware exception. No fixed release exists. Since then the required `deps-scan` check fails on every PR, so nothing can merge. Compass never calls ImageMath.

**Done when**
- The backend scan works like the frontend's allowlist (COM-1902). An advisory with no fixed release can be allowed by ID in `app/backend/audit-allowlist.json`, with its reason and a look-again date. Past that date it fails the scan again. Every other advisory still fails.
- The Pillow advisory is allowed until 5 Jan 2027, with the reason "Compass never uses ImageMath; no fixed release yet".
- Once Pillow ships a fix, the entry goes and the lock moves to that release.