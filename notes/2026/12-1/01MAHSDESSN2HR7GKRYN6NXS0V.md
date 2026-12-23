---
id: 01MAHSDESSN2HR7GKRYN6NXS0V
created: 2026-12-23T15:48:14.265553Z
updated: 2026-12-23T17:45:10.408156Z
type: task
title: 'Release-line rule (COM-2703) fires where it shouldn''t: .NET Framework advisories make every modern .NET machine Possible, old macOS fixes make newer macOS Possible; and nobody can see a version''s reason'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2705
sprint: shmmcvn
comments:
- id: 01MAJ03JG8WMYX4H0FPNVK4VK8
  author: Steve Vine
  at: 2026-12-23T17:45:10.40788Z
  text: |-
    Built and merged: PR #2692, main 192c28cae. Not deployed. Nothing stored changes, so no tidy is needed.

    What changed
    - An old fix published late no longer makes newer release lines Possible. Compass now knows the newest fix each line had before an advisory. If the advisory names a fix behind that, it isn't treated as new. This is general, with no product named. For Edge, whose lines are its build numbers, only a whole release behind counts, because Microsoft revises the build it names later. Edge is unchanged.
    - .NET Framework is now a family of its own, set in the shared version table's configuration. The table gains a general "family", and no code names a product. An advisory naming only Framework builds says nothing about a .NET 5–10 runtime.
    - Software entry ▸ Security tab: this case now reads "No fix stated for its release line: possible" and counts among those to check.
    - Vulnerabilities ▸ Settings ▸ inferred-findings preview: each product under "Where it comes from" has a Why link. It opens the product's versions, the five with most findings first and then "Other versions". Each shows how many findings are Confirmed, Known exploited or Possible, and why. The figures add up to the product's line.

    Measured on Test Company's data (staging export, preview rebuilt offline, main → this change)
    - Total: Confirmed 766,794 → 766,794; Known exploited 1,146 → 1,146; Possible 1,149,950 → 1,143,905 (−6,045).
    - Edge: identical (273,929 / 374 / 126,951). The 21,370 not affected → Possible on Edge 157–159 is unchanged machine by machine. Chrome is unchanged.
    - .NET: Possible 36,520 → 30,837 (−5,683). Confirmed 8,752 and Known exploited 160 are unchanged. The six Framework-only advisories and CVE-2026-96222 are not affected on 5.0–10.0 again. CVE-2026-62902 stays Possible on 10.0, as intended. CVE-2026-50646/50649/50650 (July 2026, fixes for 8.0 and 9.0 only) now read the same way on 10.0, +3,060; before, their Framework builds hid them. That's why the drop is about −5,700, not the −7,500 expected.
    - macOS: Possible 13,346 → 12,984 (−362). Confirmed and Known exploited are unchanged. The four macOS 27.3.1 machines stay Possible. That comes from current December advisories naming fixes only for macOS 15 and 26 (for example CVE-2026-145419), not from old fixes.

    To look at on staging once it's deployed:
    - The preview's Why on .NET and on macOS.
    - A .NET or Edge Software entry's Security tab, for the new wording.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found in the pre-UAT check of COM-2703 on 23 Dec (staging 67478bbe9). The cause was worked out by COM-2703's builder, read only, rebuilding Test Company's preview offline to its exact figures.

**Edge behaves as intended.** It gains 21,370 Possible on Edge 157–159 that were wrongly "not affected" before. On the 24 machines on 151/153, 12,827 judgements move from Confirmed to Possible, but most stay Confirmed under Chrome. Two other effects are wrong:

**(a) Old fixes counted as new.** The rule decides which release lines were "already out" from the advisory's date. When an advisory's named fix is already behind a newer fix on the same line, it is an old fix, and lines released since carry it.
- macOS: about 300 judgements on macOS 26 and 27 became Possible against fixes made in 15.1, 15.6, 14.2 or 15.8. Examples: CVE-2024-44210 and CVE-2023-43010. The four extra macOS machines in the preview (39 → 43, all on 27.3.1) come from this.
- .NET: CVE-2026-96222 (only 8.0.0–8.0.5, a 2024 fix) makes 814 machines on 9.0 and 10.0 Possible.

**(b) .NET Framework read as older .NET release lines.** Six advisories name only .NET Framework builds (2.0.50727, 3.0.30729, 4.7.x, 4.8.x): CVE-2026-62872, -65810, -102869, -108398, -97788 and -97801. They now make **all 1,154 machines with modern .NET (5.0–10.0) Possible**, about 6,900 false Possible. Before COM-2703 they were rightly not affected. Framework shares .NET's numbering, so the rule reads 4.8 as a line kept beneath 10.0.

**(c) Nobody can see a version's reason.**
- The preview shows no reasons.
- A Software entry's Security tab words "no fix stated for this release line" as "Its release line is affected", which says the opposite.

**Done when**
- (a) The release-line rule doesn't fire for an advisory whose named fix is already behind a newer fix on that line from an earlier day. macOS 26/27 and .NET 9/10 are no longer Possible for those. General, no product named.
- (b) .NET Framework 2.x–4.x is a separate family, through configuration only (the version table, or the software map filing Framework advisories under their own product), never code that knows .NET. The six advisories are not affected on modern .NET again.
- (c) The Security tab says "No fix stated for this release line: possible" (or similar) for this case, never "affected". The preview can show, per product and version, why it's Confirmed or Possible, e.g. on expanding a "Where it comes from" line.
- CVE-2026-62902 (fixes named for 8.0 and 9.0, not 10.0) stays Possible on 10.0. That's the rule doing what it says; note it in the PR.
- Benchmark cases for (a) and (b). Test Company's preview worked out again, and the PR states the before and after (expect .NET Possible about −7,500, macOS about −300).