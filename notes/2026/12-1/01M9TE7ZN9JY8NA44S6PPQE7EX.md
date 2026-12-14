---
id: 01M9TE7ZN9JY8NA44S6PPQE7EX
created: 2026-12-14T14:10:28.649189Z
updated: 2026-12-14T14:10:32.165829Z
type: task
title: 'Device window: the line under the name still says "Windows 10.0.26100.2605" for a Windows 11 laptop'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2556
sprint: sajrxtp
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found on staging (`c2561d895`), 14 Dec 2026, while checking COM-2548 before handing it over.

## What's wrong
COM-2548 gave every device one operating system name. The Devices list and Device details use it, but the line under the name at the top of the device window still shows Entra ID's or a feed's own words. E2E-LT-01 says "Windows 11 Enterprise 24H2" in the list and "Windows 10.0.26100.2605" at the top of its window.

## Done when
- [ ] The line under the name reads the same as the list: "Windows 11 Enterprise 24H2".
- [ ] Opened from Access by someone who can't see Inventory, it stays as it is: Entra ID's own words are all there is.
- [ ] Staging's fake laptops include one on 23H2 and one on 24H2 whose edition no source names. The first one made for COM-2549 was in fake Automox, which names it.

## Notes
- Front end and fake data only: no migration, no API change. Stacked on COM-2554, which edits the same notes on the fake laptops.
- Code: `access/DeviceDetailModal.tsx`.
