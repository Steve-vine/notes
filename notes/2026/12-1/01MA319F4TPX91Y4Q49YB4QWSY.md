---
id: 01MA319F4TPX91Y4Q49YB4QWSY
created: 2026-12-17T22:17:15.674934Z
updated: 2026-12-17T22:58:30.174243Z
type: task
title: 'Discovered ▸ Software: SQL Server Management Studio 18 isn''t offered the SQL Server 2016 entry'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2610
sprint: szastez
comments:
- id: 01MA331P1V1EG17SS11810E2CR
  author: Steve Vine
  at: 2026-12-17T22:47:57.755333Z
  text: |-
    Done: merged to main in PR #2600 (84458e2ad), deploying to staging now.

    When an application is compared with an operating-system or database entry, its own version now counts as well as its name. It's offered the entry only where the two share a number: SQL Server Management Studio 18 isn't offered SQL Server 2016 (13.0), while SQL Server 2019 LocalDB is still offered SQL Server 2019. Applications offered other applications are unchanged.

    No migration, no API change. The suggestion tests pass (53).
- id: 01MA33MZMYJW9KSBGT5BQTS2AT
  author: Steve Vine
  at: 2026-12-17T22:58:30.17403Z
  text: |-
    Pre-UAT: Passed on staging (84458e2ad), E2E Test Company, 17 Dec 2026.

    1. Discovered > Software, searched "SQL": SQL Server Management Studio 18 now has No suggestion. It used to be offered SFT-18 Microsoft SQL Server 2016 Standard.
    2. SQL Server 2019 LocalDB, SQL Server 2012 Native Client 11 and OLE DB Driver 19 still have no suggestion. There's no SQL Server 2019 entry in E2E for LocalDB to be offered; the automated tests cover that case.
    3. Windows 11 is still offered SFT-28 Windows 11 Pro 24H2 (same release, other edition), and Windows 10 Pro 22H2 still has none.

    Screenshots: ~/compass-uat/sprint-141/COM-2610/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found by Claude on staging while retesting COM-2607 (17 Dec 2026).

## What's wrong
COM-2607 stopped Compass suggesting entries for other releases. SQL Server 2019 LocalDB, Native Client 11 and OLE DB Driver 19 now have no suggestion, as they should. SQL Server Management Studio 18 is still offered SFT-18 Microsoft SQL Server 2016 Standard: its name has no release in it, so the rule let it through. It's a different product, and its own version (18) doesn't fit 2016 (13.0) either.

## Done when
- [ ] An application isn't offered an operating-system or database entry when neither its name nor its version shares a number with the entry's name or version: SSMS 18 isn't offered SQL Server 2016
- [ ] SQL Server 2019 LocalDB is still offered a SQL Server 2019 entry
- [ ] Applications offered other applications are unchanged (7-Zip 23 is still offered 7-Zip 19)

## Notes
- `core/discovery/software_view.py` `_another_release`.
- Independent: no migration, no API change.