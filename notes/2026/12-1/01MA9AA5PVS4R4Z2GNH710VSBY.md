---
id: 01MA9AA5PVS4R4Z2GNH710VSBY
created: 2026-12-20T08:50:22.555031Z
updated: 2026-12-20T15:15:57.224297Z
type: task
title: 'An advisory''s open-ended "before 10.0.14" no longer marks every .NET 8 copy as affected: each installed version is judged against the fix for its own release line'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2642
sprint: szastez
comments:
- id: 01MA9PS17YR9245KN0QM48MADS
  author: Steve Vine
  at: 2026-12-20T12:28:12.414056Z
  text: |-
    Built and merged: PR #2633, 20 Dec.

    What changed: when an advisory gives one fix per release line (e.g. ".NET 8 before 8.0.33, .NET 9 before 9.0.12, .NET 10 before 10.0.14"), each installed version is now judged only against its own line. A .NET 8 copy is no longer called affected because the ".NET 10 before 10.0.14" line technically covers 8.0.x too. Rules:
    - your version is on a line the advisory names: judged against that line's fix, as before
    - your version is on another line the advisory names a fix for: not affected by that open-ended line
    - your version is older than every line named: judged as before (still affected)
    - otherwise (a line the advisory doesn't mention between named ones): "Its release line is affected", left for a person to decide.
    A single "before X" with no other lines is read exactly as before.

    Tests: a new test covers .NET (several lines), release candidates, a gap between lines, OpenSSL, a single range, and .NET Framework. The Security Feed product, advisory, match, raising and server-version tests all pass, as does the full unit suite.

    Also in this PR: a change-log test that broke on every PR from 09:00 today (it held a fixed "tomorrow" date) now dates its release a day from now.

    What to check (after release): SFT-30 .NET 8 ▸ Advisories: advisories with per-line fixes read Affected only on copies below their own 8.0 fix. With COM-2643, those copies count as patched.
- id: 01MAA0C658DX2D2QV1HTRTF3R9
  author: Steve Vine
  at: 2026-12-20T15:15:57.224046Z
  text: |-
    Pre-UAT on staging (0ebcb9987, 20 Dec ~15:25 UTC), E2E Test Company, as E2E Admin A: **Passed**.
    SFT-32 .NET 8 runs 8.0.33 on one server.
    - CVE-2026-105016 (8.0.0 to before 8.0.32, plus open-ended "before 9.0.21", "before 10.0.14" and "before 11.0.0-rc.2") reads "Patched everywhere". The 10.x/11.x open-ended lines no longer catch 8.0.33.
    - CVE-2026-47304 (fixed in 8.0.29, with "before 10.0.10" and .NET Framework ranges) reads Patched everywhere.
    - CVE-2026-111497 (known exploited, fixed in 8.0.33) reads "Patched everywhere: 1 server", which is right at 8.0.33.
    - The Visual Studio RCEs fixed in 8.0.34 read "Not patched on 1 of 1 server". The advisory list is Not patched 17 / Patched 100 of 117.
    Still to see on production: SFT-30's per-copy counts (MPATLHVHOST1 at 8.0.34), and that no known-exploited vulnerability is raised for a server past its line's fix.
    Screenshots: ~/compass-uat/141/COM-2642/
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found with Steve on production, 20 Dec 2026, on Software ▸ SFT-30 .NET 8 ▸ Security. He asked why every known advisory is listed with no way to tell which ones are patched.

## What's wrong
The Security tab is meant to leave out an advisory once every installed copy is on a fixed version. For .NET 8 it lists 88 advisories, and most of them mark **all 1,142 devices and all 11 servers** as "Affected", including copies on 8.0.34 that are past the fix.

| Advisory | Fixed for .NET 8 in | Marked affected | Should be |
|---|---|---|---|
| CVE-2026-111497 (known exploited) | 8.0.33 | 158 devices, 6 servers | right |
| CVE-2026-114151 / 114152 / 114158 / 114159 / 118745 | — | 182 devices, 6 servers | right |
| CVE-2026-105016 | 8.0.32 | 1,142 devices, 11 servers | only copies below 8.0.32 |
| CVE-2026-47304 | 8.0.29 | 1,142 devices, 11 servers | only copies below 8.0.29 (a handful) |
| CVE-2026-85363, 70007, 70035, 70174, 96224, 83520, 96235, 87697, 69439, 69522, 71328, 96957… | 8.0.31 / 8.0.32 | 1,142 devices, 11 servers | only copies below the fix |

Example: MPATLHVHOST1 runs 8.0.34, and CVE-2026-47304 (fixed in 8.0.29) lists it as affected.

The advisories that come out right state every range with a start, e.g. "8.0.0 to before 8.0.33". The ones that come out wrong **also** carry open-ended ranges for other release lines: "before 10.0.14", "before 9.0.21", "before 11.0.0-rc.2". 8.0.34 is "before 10.0.14", so it reads as affected. Old .NET Framework ranges ("before 4.8.4803.0") don't catch it, because 8.0.34 is past them.

**Why (technical):** `core/security_feed/matching.py` (`verdict_of`, `_each_system`, `_inside`) treats each range on its own and calls a version affected if any range contains it. An open-ended `before X` from the feed's affected rows (FeedItemAffected) contains every lower version, so it catches every older release line.

## What people see after the fix
- A copy is judged against the fix for **its own release line**. If the advisory names a fixed version on that line (8.0.32 for 8.x), the copy is affected only below it. A later line's "before 10.0.14" no longer catches 8.0.34.
- An open-ended "before X" still counts for X's own release line, and for a version older than every line the advisory names (e.g. "before 8.0.32" still catches a 7.x copy, as today).
- Where nothing settles which line applies, the verdict stays "Its release line is affected" or "Versions can't be compared", for a person to decide on Security Feed ▸ Matches. It is never shown as plainly Affected.
- This applies everywhere Compass reads these verdicts: Software ▸ Security, a technology asset's Software tab advisory marks, the Security Feed item's "who is exposed", Matches, and vulnerabilities raised for known-exploited advisories (`_raisable`). An open-ended range on a known-exploited advisory could raise vulnerabilities on servers that are already patched today.

## Done when
- [ ] On production after release, SFT-30 .NET 8: CVE-2026-105016 and CVE-2026-47304 list only the copies below 8.0.32 and 8.0.29. MPATLHVHOST1 (8.0.34) is not among them. Advisories where every copy is past the fix drop off the list, and the advisory count falls well below 88.
- [ ] CVE-2026-111497 still lists the same 158 devices and 6 servers.
- [ ] A test with one advisory carrying "8.0.0 to before 8.0.32", "before 9.0.21" and "before 10.0.14" finds 8.0.31 affected, 8.0.34 not affected, 9.0.20 affected, 10.0.15 not affected, and 7.0.5 affected.
- [ ] No known-exploited vulnerability is raised for a server on a version past its line's fix. Check that existing open records from such a raise (if there are any) close at the next run, as fixed.

## Notes
- General rule only. It reads the version strings the feed gives and knows no product: no .NET-specific code.
- Independent: backend only, no migration, no API change.
- Must keep the exact Windows and Linux judgements (COM-2249, distro fixes) unchanged; they don't use these ranges.
- **Don't start yet**: log-only session; Steve gives the word to build.