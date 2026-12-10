---
id: 01M9GG384FWT0KZSD978NMAH4J
created: 2026-12-10T17:30:26.319069Z
updated: 2026-12-10T17:31:27.138657Z
type: task
title: Discovered software titles don't repeat a version the name already carries ("Java 8 Update 381 8", "Microsoft 365 Apps for enterprise - en-gb 16")
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2518
sprint: sajrxtp
assignee: steve
label:
- bug
priority: low
task_status: active
---
Found in pre-UAT of COM-2501 on staging edb9fb675 (10 Dec, E2E Test Company, E2E Admin A).

## What's wrong
Discovered ▸ Software adds the major version to every title. For device software, whose names come from Windows and often already include the version, that reads badly: "Java 8 Update 381 8", "Microsoft 365 Apps for enterprise - en-gb 16". (Server software does the same; package names there rarely carry a version.)

## Done when
- [ ] A title whose name already contains its major version as a word isn't given it again ("Java 8 Update 381"); others keep it ("Google Chrome 131", "7-Zip 23").
- [ ] Grouping is unchanged (still once per title and major version); only the words shown.
- [ ] Staging: E2E Test Company shows "Java 8 Update 381 · 4 devices".

Independent.