---
id: 01MA319F4TPX91Y4Q49YB4QWSY
created: 2026-12-17T22:17:15.674934Z
updated: 2026-12-17T22:20:10.369566Z
type: task
title: 'Discovered ▸ Software: SQL Server Management Studio 18 isn''t offered the SQL Server 2016 entry'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2610
sprint: szastez
assignee: steve
label:
- bug
priority: medium
task_status: active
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