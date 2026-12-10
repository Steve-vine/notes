---
id: 01M9G55TJ2RYEBY76SQJPBEGD9
created: 2026-12-10T14:19:36.386578Z
updated: 2026-12-10T14:22:17.563941Z
type: task
title: 'Inventory ▸ Devices rows: Sources fits on one line, OS shows the release for every device, and the merge, split and Gone wording is clear when two devices share a name'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2509
sprint: sajrxtp
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found in pre-UAT of COM-2498 and COM-2497 on staging 9e400f309 (10 Dec, E2E Test Company, E2E Admin A). Screenshots: ~/compass-uat/sajrxtp/COM-2498/.

## What's wrong
- **Sources makes every row about 300 px tall.** The column prints each source's full name ("Fake Automox (staging test, COM-2502) · Devices, Fake Intune …"), wrapping onto 10–15 lines. With three sources only two laptops fit on a screen. COM-2498 asked for an icon (or short pill) per source, with that source's last-seen date on hover. The full name belongs in the hover and the pop-up.
- **OS for devices only from feeds shows the raw build:** "Windows 10.0.26100.2605", "Windows 11 Enterprise 26100". Directory devices on the same tab already read "Windows 11 24H2" (ADR 0150 support). A feed device should read the same.
- **Window titles when both rows have the same name** don't tell them apart: "E2E-LT-09 and E2E-LT-09 are not the same", "Merge E2E-LT-09 into E2E-LT-09", "Split Fake SentinelOne (staging test, COM-2502) · Devices's E2E-LT-09 off E2E-LT-09". Name each by its source(s) or serial number, and drop the "Devices's". Activity has the same wording.
- **The Gone filter's default says "All" but leaves gone devices out.** The real all is "Gone or not". The default should say what it shows, e.g. "Not gone".
- **A device known only from feeds opens with a button that has no address**, while directory devices are links (`&device=…`), so it can't be bookmarked or shared.
- **A Collection integration's Feeds tab** still says a feed brings data "into Vulnerabilities, Inventory or Secrets". Add Devices.

## Done when
- [ ] Sources is one line per row, with each source's name and last-seen date on hover.
- [ ] OS reads as a release for feed devices as it does for directory devices.
- [ ] Merge, Not the same and Split titles and Activity lines tell same-named devices apart.
- [ ] The Gone filter's default label says what it shows.
- [ ] A feed-only device has an address that opens its pop-up.
- [ ] The Feeds tab intro names Devices.

Independent (no migration, no API change, unless the OS release needs a new field).