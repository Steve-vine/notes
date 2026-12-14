---
id: 01M9TE7ZN9JY8NA44S6PPQE7EX
created: 2026-12-14T14:10:28.649189Z
updated: 2026-12-14T15:03:57.272696Z
type: task
title: 'Device window: the line under the name still says "Windows 10.0.26100.2605" for a Windows 11 laptop'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2556
sprint: sajrxtp
comments:
- id: 01M9TF3K6167JDE3ENRGASFDR7
  author: Steve Vine
  at: 2026-12-14T14:25:33.377542Z
  text: |-
    Merged to main in PR #2546 (83dc14f4c). Not on staging yet.

    - The line under the name at the top of the device window now reads as the list does: "Windows 11 Enterprise 24H2".
    - Opened from Access by someone who can't see Inventory, it still shows Entra ID's own words.
    - Fake laptops: E2E-LT-28 (23H2) and a new E2E-LT-29 (24H2) are now only in fake Intune, so no source names their edition. They appear on staging only once its fake device data is replaced, which Steve hasn't approved yet.

    Checked: the window's and the Devices list's tests. Not checked in a browser yet.
- id: 01M9TH7B498NMJE2ZCE0QX5457
  author: Steve Vine
  at: 2026-12-14T15:02:33.353176Z
  text: |-
    Pre-UAT on staging 373d116e2, E2E Test Company: **Passed** for the window.

    The line under the name now matches the list: E2E-LT-01 "Windows 11 Enterprise 24H2", E2E-LT-11 "Windows 10 Pro 22H2", E2E-LT-28 "Windows 11 Enterprise 23H2", E2E-MAC-01 "macOS 15.2".

    **Not done:** the two fake laptops whose edition no source names. They need staging's fake device data replaced, which Steve hasn't approved yet.

    **Couldn't check:** the window opened from Access by someone who can't see Inventory is only tested automatically.

    Screenshots: ~/compass-uat/sajrxtp/COM-2556/
- id: 01M9TH9X2RPXEFMFY9B0ETZ2YE
  author: Steve Vine
  at: 2026-12-14T15:03:57.272417Z
  text: 'Testing session, staging 373d116e2, 14 Dec: **Passed**. E2E-LT-11''s window says "Windows 10 Pro 22H2, build 19045.5247", and "Windows 10.0…" no longer appears anywhere in it. Only this one laptop was opened.'
assignee: steve
label:
- bug
priority: medium
task_status: review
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
