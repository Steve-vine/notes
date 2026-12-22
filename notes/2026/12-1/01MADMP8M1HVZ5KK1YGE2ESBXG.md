---
id: 01MADMP8M1HVZ5KK1YGE2ESBXG
created: 2026-12-22T01:08:42.24154Z
updated: 2026-12-22T01:08:46.602763Z
type: task
title: The backend dependency scan can allow a no-fix advisory by ID, with a reason and a date to look again (Pillow ImageMath, GHSA-rr9w-vmjp-9cg9)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2685
sprint: shmmcvn
assignee: steve
label:
- chore
priority: high
task_status: active
---
**Why**
On 22 Dec at 00:26 UTC, GitHub published GHSA-rr9w-vmjp-9cg9 (CVE-2026-137940) against Pillow up to and including 13.0.0: ImageMath integer division and modulo can trigger a hardware exception. No fixed release exists. Since then the required `deps-scan` check fails on every PR, so nothing can merge. Compass never calls ImageMath.

**Done when**
- The backend scan works like the frontend's allowlist (COM-1902). An advisory with no fixed release can be allowed by ID in `app/backend/audit-allowlist.json`, with its reason and a look-again date. Past that date it fails the scan again. Every other advisory still fails.
- The Pillow advisory is allowed until 5 Jan 2027, with the reason "Compass never uses ImageMath; no fixed release yet".
- Once Pillow ships a fix, the entry goes and the lock moves to that release.