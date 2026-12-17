---
id: 01MA2XJKAM2E52TCKRTTR3J4X0
created: 2026-12-17T21:12:20.564733Z
updated: 2026-12-17T21:48:26.107493Z
type: task
title: 'Discovered ▸ Software: a suggestion never names another release or another product, and a product''s support dates say which edition each belongs to'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2607
sprint: szastez
comments:
- id: 01MA2ZMJYTR2XGRNK8NSVMH9Q3
  author: Steve Vine
  at: 2026-12-17T21:48:22.874022Z
  text: |-
    Done: merged to main in PR #2597. It reaches staging with the next deploy, and I'll check it there.

    What changed
    - An operating system, database, runtime or Kubernetes version is no longer offered an entry for another release or another product. Windows 10 and 11 aren't offered Windows Server 2019, and Windows 11 24H2 isn't offered 26H2. "24H2" now counts as a release just as "2019" does.
    - An application that names its release, such as SQL Server 2019 LocalDB, isn't offered an entry for a different one, such as SQL Server 2016.
    - The same release in another edition is still offered.
    - Where two versions on a product's row share a number, each date names its edition: "24H2 Enterprise", "24H2, edition not known".
    - Undo says the entry no longer lists the technology assets and devices it was found on.
    - Set approved (COM-2601) lists the chosen software one per line.

    No migration, no API change. The suggestion and screen tests pass.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found by Claude on staging while testing COM-2599 (17 Dec 2026).

## What's wrong
1. **Suggestions name the wrong release or product.** In E2E Test Company, Windows 10 and Windows 11 are offered "Windows Server 2019" and other Windows 11 releases, and "SQL Server 2019 LocalDB" is offered SQL Server 2016. COM-2599 says a suggestion is the same product in the nearest version, or nothing.
2. **Windows 11's support dates list "24H2" twice** with different dates, because Pro and Enterprise end on different days. The row doesn't say which is which.
3. Undo says the entry no longer lists "the technology assets" it was found on. It should say devices too.

## Done when
- [ ] An operating system, database, runtime or Kubernetes version is never offered an entry for another release, or another product
- [ ] An application that names a release (SQL Server 2019 LocalDB) isn't offered an entry for a different one
- [ ] The same release in another edition is still offered
- [ ] Where two versions on a product's row share a number, each date names its edition, or says it isn't known
- [ ] Undo mentions devices

## Notes
- `core/discovery/software_view.py`: names are compared with their numbers removed, and "24H2" isn't recognised as a version.
- Independent: no migration, no API change.