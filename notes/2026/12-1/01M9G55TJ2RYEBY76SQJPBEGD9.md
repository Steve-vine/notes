---
id: 01M9G55TJ2RYEBY76SQJPBEGD9
created: 2026-12-10T14:19:36.386578Z
updated: 2026-12-10T17:30:55.927975Z
type: task
title: 'Inventory ▸ Devices rows: Sources fits on one line, OS shows the release for every device, and the merge, split and Gone wording is clear when two devices share a name'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2509
sprint: sajrxtp
comments:
- id: 01M9G68ME8N82ZXWBV5R281ZV2
  author: Steve Vine
  at: 2026-12-10T14:38:37.000683Z
  text: |-
    Fixed in PR #2499 (auto-merge on; not deployed yet).

    - Sources: each source is now a short pill with the service's own name, without the feed's or a note in brackets ("Entra ID", "Fake Intune"), all on one line. Hovering a pill shows the source's full name and when it last saw the device. Clicking opens the pop-up, which keeps the full names.
    - OS: a device only feeds have seen now reads its Windows release ("Windows 11 24H2"), as directory devices do. This works whether the feed gives a full build, a bare one ("26100") or the build in the system's name. The devices list gained one read-only field for this.
    - Merge, Not the same and Split: when two devices share a name, the window titles and Activity add each device's serial number, or its sources when there is no serial number to tell them apart. For example: "Merge E2E-LT-09 (from Fake SentinelOne · Devices) into E2E-LT-09 (serial number E2EX0009)". Split now reads "Split Fake SentinelOne (…) · Devices off E2E-LT-09", without the "Devices's".
    - Gone filter: the default reads "Not gone".
    - A device known only from feeds: its name is a link with its own address (&ddevice=…) that opens its pop-up.
    - Feeds tab: the intro says Vulnerabilities, Inventory, Devices or Secrets.

    All the Done-when lines are ticked from local tests. Each one still wants a look on staging after the next deploy.
- id: 01M9GG451QMSP3ZQHAF6F8VS84
  author: Steve Vine
  at: 2026-12-10T17:30:55.927783Z
  text: |-
    Pre-UAT (Claude), 10 Dec ~17:25 GMT, staging edb9fb675, E2E Test Company, E2E Admin A: **Passed.**
    - Sources: one line of short pills ("Fake Automox", "Fake Intune", "Fake SentinelOne"). Hover gives "Fake SentinelOne (staging test, COM-2502) · Devices, Last seen 10 Dec 2026".
    - OS: feed devices read "Windows 11 24H2" / "Windows 11 23H2", like directory devices.
    - Merge title on the LT-09 pair: "Merge E2E-LT-09 (serial number To Be Filled By O.E.M.) into E2E-LT-09 (serial number E2EX0009)". It tells them apart. Cancelled; the pair is left for Steve.
    - Gone filter defaults to "Not gone".
    - The feed-only LT-09 row is a link with its own address (&ddevice=…).
    - Feeds tab: "…into Vulnerabilities, Inventory, Devices or Secrets…".
    - Found alongside: "To Be Filled By O.E.M." is a firmware placeholder, and the join treats it as a real serial. → COM-2515 (high). Also LT-09's SentinelOne row has a second pill pointing at its gone old record. → COM-2516.
    Screenshots: ~/compass-uat/sajrxtp/COM-2509/.
assignee: steve
label:
- bug
priority: medium
task_status: review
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
- [x] Sources is one line per row, with each source's name and last-seen date on hover.
- [x] OS reads as a release for feed devices as it does for directory devices.
- [x] Merge, Not the same and Split titles and Activity lines tell same-named devices apart.
- [x] The Gone filter's default label says what it shows.
- [x] A feed-only device has an address that opens its pop-up.
- [x] The Feeds tab intro names Devices.

Independent (no migration, no API change, unless the OS release needs a new field).