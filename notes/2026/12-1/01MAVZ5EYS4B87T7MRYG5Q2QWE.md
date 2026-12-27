---
id: 01MAVZ5EYS4B87T7MRYG5Q2QWE
created: 2026-12-27T14:41:08.057145Z
updated: 2026-12-27T16:56:56.54867Z
type: task
title: A range stored as "can't compare" before a comparison fix is read again once Compass can compare it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2742
sprint: shmmcvn
comments:
- id: 01MAVZXMENADTFHES8ZSD3W686
  author: Steve Vine
  at: 2026-12-27T14:54:20.11773Z
  text: |-
    PR: https://github.com/RootCause-IT/compass/pull/2731 (independent: no migration, no API change; auto-merge on).

    What changed: a range marked "can't compare" now keeps its bounds next to the reason, and every deploy (retidy) reads it again. If the bounds now come in order, it becomes an ordinary range. If they still don't, it stays "can't compare" and the reason is rewritten. Inference also re-reads stored ranges when it judges, so a revived range is judged normally.

    Ranges already stored without bounds (CVE-2026-18503) get their bounds back from the reason text. Compass always writes that reason itself, in one fixed form ("the range starts at X, after its end (before Y)"). The raw words are never parsed, because they may be the source's own. Anything that doesn't match that form is left as it is.

    After the release, check on production: CVE-2026-18503 reads "3.16.0a1 to before 3.16.0" and is gone from Maintenance. VMware Workstation's "25H2 to before 25H1U1" and WSL's NVD range stay listed.
- id: 01MAW45N49587Q39EN9G78VYX7
  author: Steve Vine
  at: 2026-12-27T16:08:37.257247Z
  text: |-
    Pre-UAT on staging cca92d10e and d1531d66c, E2E Test Company, 27 Dec ~16:15: **Couldn't check** the main case on staging; E2E has no advisory with a range stored as "can't compare".
    - What could be seen: both deploys' after-deploy job (which re-reads stored ranges) completed, and Security Feed ▸ Maintenance loads normally.
    - Benchmark: 217 cases, 0 breaks.
    - The PR's unit and integration tests cover the revived range, the genuinely backwards range and running it twice.
    - To check on production after v0.64.0: CVE-2026-18503 reads "3.16.0a1 to before 3.16.0" with no can't-compare note and leaves Maintenance. VMware Workstation's "25H2 to before 25H1U1" stays listed. I'll do this check myself after the release.
- id: 01MAW6Y4F4M2NR83MH2FDVPQFY
  author: Steve Vine
  at: 2026-12-27T16:56:56.548439Z
  text: |-
    Production, v0.64.0 (27 Dec, after the post-deploy re-read at ~16:51): Passed.
    - CVE-2026-18503 (Python) now reads "3.16.0a1 to before 3.16.0" with 3.16.0 among the fixes. There is no "can't compare" note.
    - Maintenance ▸ versions no rule reads no longer lists it.
    - The genuinely backwards ranges stay listed, as they should: VMware Workstation "25H2 to before 25H1U1", and the two WSL "5.0.0.0 to before 3.0.x" ranges.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found 27 Dec 2026** on production v0.63.0, checking that COM-2732 took effect.

**What's wrong.**
- CVE-2026-18503 (Python) still reads "3.16.0a1 to before 3.16.0 (can't compare: the range starts at 3.16.0a1, after its end (before 3.16.0))", and Security Feed ▸ Maintenance still lists it, although COM-2732 (in v0.63.0) makes 3.16.0a1 sort before 3.16.0.
- Cause (confirmed in code): `versions.tidy_range` (COM-2702) turns a range that reads as starting after its end into `{"raw": words, "cant": why}` and **drops its bounds**; `tidy_range` returns a `cant` range untouched, and `retidy` (run by the post-upgrade Job on every deploy) only calls `tidy_range`. So a range stored as can't-compare under an older comparison is never read again: COM-2732 fixes ranges ingested from now on, not the ones already stored.
- Staging couldn't show it (E2E has no such advisory); only tests covered COM-2732.

**Fix.**
- A can't-compare range keeps its bounds (e.g. kept beside `cant`), and `tidy_range`/`retidy` re-reads a `cant` range from its bounds on every deploy: if the bounds now compare in order, it becomes a normal range again; if not, it stays can't compare with the reason refreshed.
- Ranges already stored without bounds: recover them — Compass wrote their `raw` words itself from the bounds (`_span`, e.g. "3.16.0a1 to before 3.16.0"), so parse those back, or re-read the source record; say which and why.
- Matching and the Advisories/Security tabs follow; company matches are re-run by `retidy` as today.
- General, no product names. Prefer no migration (the ranges are JSON); say so if one is needed.

**Done when**
- A test: a range stored as can't compare by the old comparison ("3.16.0a1 to before 3.16.0", bounds dropped) is a normal range after `retidy`; a genuinely backwards range ("5.0.0.0 to before 3.0.1") stays can't compare; running `retidy` twice changes nothing the second time.
- After release, CVE-2026-18503 on production reads "3.16.0a1 to before 3.16.0" with no can't-compare note, and Maintenance no longer lists it. VMware Workstation's "25H2 to before 25H1U1" and WSL's NVD range stay listed (they really are backwards).
- Note in the PR whether it's independent.