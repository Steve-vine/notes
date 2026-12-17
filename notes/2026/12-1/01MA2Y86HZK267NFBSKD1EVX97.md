---
id: 01MA2Y86HZK267NFBSKD1EVX97
created: 2026-12-17T21:24:08.383521Z
updated: 2026-12-17T22:20:43.215799Z
type: task
title: A technology asset linked to its device shows the device's make, model and serial number, whatever its Form says
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2608
sprint: szastez
comments:
- id: 01MA2Z95HJW8DGBBMV8AVYZFZD
  author: Steve Vine
  at: 2026-12-17T21:42:08.690571Z
  text: |-
    Done: merged to main in PR #2598. It reaches staging with the next deploy, and I'll check it there.

    A technology asset linked to its device now shows the device's make, model and serial number, each with the source that reported it, even when nobody has recorded the asset's Form. An asset with no device that isn't physical still leaves them out.

    No migration, no API change. Tests for the Specification and the asset page pass.
- id: 01MA31FSTF39594J3YSPYD8GDZ
  author: Steve Vine
  at: 2026-12-17T22:20:43.21561Z
  text: |-
    Pre-UAT: Passed on staging (4e41ec407), E2E Test Company, 17 Dec 2026.

    1. Opened AST-95 E2E-LT-03, a test asset with no Form recorded, and linked it to its device DEV-990 from the asset's page.
    2. Under Specification > System it now shows Make Lenovo, Model ThinkPad T14 Gen 5 and Serial number E2EX0003, each "from Fake Intune (staging test, COM-2502) · Devices", beside the build and last seen.
    3. Form still reads Not known; nothing else changed.

    AST-95 is left linked as test data.

    Screenshots: ~/compass-uat/sprint-141/COM-2608/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found by Claude on staging while testing COM-2604 (17 Dec 2026).

## What's wrong
Link a technology asset to its device and the Specification fills in the build and last seen, but not the serial number, make or model. Those three rows only show once a person has recorded the asset's Form as Physical, and most assets have no Form recorded.

## Done when
- [ ] A linked asset shows the device's make, model and serial number, each with its source, with no Form recorded
- [ ] An asset that isn't physical and has no device still doesn't show them

## Notes
- `frontend/src/inventory/Specification.tsx` hides them. The API already sends them.
- Independent: no migration, no API change.