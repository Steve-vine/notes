---
id: 01MB8JFZN8C8RTJ0ZD0CHNTB3Q
created: 2027-01-01T12:09:48.968286Z
updated: 2027-01-01T12:10:36.746695Z
type: task
title: 'Support dates: a release Compass has no dates for reads Support unknown, SQL Server service packs read their own release, and the out-of-support reason names the release that ended'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2817
sprint: svc4rgm
assignee: steve
label:
- bug
priority: high
task_status: backlog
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