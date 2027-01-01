---
id: 01MB8JFZN8C8RTJ0ZD0CHNTB3Q
created: 2027-01-01T12:09:48.968286Z
updated: 2027-01-01T20:04:43.270174Z
type: task
title: 'Support dates: a release Compass has no dates for reads Support unknown, SQL Server service packs read their own release, and the out-of-support reason names the release that ended'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2817
sprint: svc4rgm
comments:
- id: 01MB8XB8DXJ1H722GA4PJXXRBE
  author: Steve Vine
  at: 2027-01-01T15:19:28.444895Z
  text: |-
    Built and merged (PR #2777), for staging with the rest of sprint 147.

    What changed:
    - Support follows the release actually installed. Where an entry records dates for several releases, each machine is judged on its own release, and a release with no dates recorded reads Not recorded rather than borrowing another's.
    - The reason names the release that ended, once, by its own Software entry where it has one.
    - A copy reported with no version doesn't hide the release beside it.

    On production after the release (read-only check, 1 Jan):
    - AST-53 and AST-66 will read Out of support (SQL Server 2016, ended 14 July 2026), as will 10 devices with 2016 LocalDB and mpwxnet2 with 2012 LocalDB.
    - 2014 and 2025 LocalDB will read Not recorded until those releases are added to SFT-85 (which has 2012, 2016, 2017, 2019 and 2022).
    - AST-29, AST-35 and AST-36 report SQL Server with no version only, so they read Not recorded.

    Checked: 252 version and benchmark tests, 7 catalogue tests, full test suite green.

    Still owed to you before any release: how many Out of support vulnerabilities it would open. Production has none now.
- id: 01MB9DNJ46YES9JA4WQ6RPH351
  author: Steve Vine
  at: 2027-01-01T20:04:43.26998Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed in part: a release with no dates reads Not recorded and the reason names it ("osquery 5 has no support dates recorded"). Couldn''t check SQL Server service packs; look at them after production is upgraded.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent.

## What's wrong
1. **Out-of-support SQL Server reads as supported.** Versions 13.3.x (2016) and 11.4.x (2012) match no release, so they read the SQL Server entry's own date, 2027-10-12, which is 2017's. SQL Server 2016 ended 2026-07-14 and 2012 ended 2022-07-12. The review found AST-53, AST-66, 10 devices, and 3 machines on 11.4.
2. **A release with no dates borrows the entry's.** ASP.NET MVC 3 on AST-56 reads "Out of support since 2024-04-09"; the entry records line "3" as ended 2020-07-14, but the version reads as line "3.0". The review saw the same borrowing for SQL Server 2014/2025 LocalDB, Remote Tools for Visual Studio (SFT-166) and Python 2.7.
3. **The reason names the wrong software.** AST-169, AST-170 and AST-177 say "Microsoft Visual C++ 2015-2022 Redistributable 14 (SFT-62), ended …". That entry has no end date; the date belongs to Visual C++ 2013 or 2012, installed beside it. "and N more" is then one too high.

## Cause
- `data/software_versions.toml`, SQL Server rows: only "13.0" and "11.0", matched as prefixes.
- `core/software_map/catalogue.py` `line_dates` falls back to the entry's own dates when the entry doesn't record the line. ADR 0198 says a release that isn't reported is Support unknown.
- `core/inventory_support.py` `_per_line` takes the worst line's date, then the caller labels it with the entry's name.

## Fix
1. SQL Server lines match on the major version (keep 10.0 and 10.50 apart).
2. An entry that records release lines reads Support unknown for a line it doesn't have. An entry with no lines keeps its own dates.
3. "3" and "3.0" are the same line.
4. The reason names the release that ended, and the count doesn't count it twice.

## Watch for
The same dates feed the Out of support vulnerabilities (`core/vulnerabilities/inference.py`), so some will open and some close. Count both on production data first and tell Steve.

## Done when
- AST-53 and AST-66 read Out of support for SQL Server 2016, and AST-56 reads 2020-07-14 for MVC 3.
- AST-169, AST-170 and AST-177 name the Visual C++ release that ended.