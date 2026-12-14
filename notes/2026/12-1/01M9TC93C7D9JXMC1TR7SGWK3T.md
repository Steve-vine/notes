---
id: 01M9TC93C7D9JXMC1TR7SGWK3T
created: 2026-12-14T13:36:08.071167Z
updated: 2026-12-14T15:18:10.894002Z
type: task
title: 'Devices: Patch status says "Out of support", not "Up to date", when a laptop''s version of Windows no longer gets updates'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2554
sprint: sajrxtp
blocked_by:
- 01M9SYJQDFQAYNXWVSMM9RCE3C
comments:
- id: 01M9TEJH9DRMPJCF5RMNGTEFBK
  author: Steve Vine
  at: 2026-12-14T14:16:14.380871Z
  text: |-
    Merged to main in PR #2544 (8175c7019). Not on staging yet.

    - Patch status reads "Out of support" in red, ahead of every other patch status, with its age like the other red pills. Hovering says what ended and when, then what is missing. The device window, the filter and Polaris say the same.
    - "Workstations are patched" fails the laptop with the same words as "Workstations run a supported operating system". Both, and the pill, read one judgement.
    - If no source names the edition, it's out of support only once the release has ended for every edition but LTSC.

    Worth knowing:
    - A company with no patch source at all can now fail "Workstations are patched". The result then says no feed answers the rest.
    - A laptop every source has dropped keeps this answer, as its other pills do.
    - There is no devices export to change. A check's own export carries the same words.

    Checked: tests for each case in the task, including 24H2 with no edition, no patch source and a Mac. Not checked in a browser yet.
- id: 01M9TH78RKDVGH9SCHTDB7CN8A
  author: Steve Vine
  at: 2026-12-14T15:02:30.931728Z
  text: |-
    Pre-UAT on staging 373d116e2, E2E Test Company: **Passed**.

    - E2E-LT-11 (Windows 10, nothing that counts missing) changed from "Up to date" to a red "Out of support". Hovering says "Windows 10 Pro 22H2: support ended 14 Oct 2025", then "No critical or high missing · 1 other". The device window says the same.
    - The Patch status filter has "Out of support", and lists 257 workstations.
    - E2E-LT-01 (24H2 Enterprise) still reads "Up to date", and E2E-MAC-01 still has no patch status.
    - Ran "Workstations are patched" (CHB-41): 30 of 50 fail, 28 for being out of support. Those 28 are the same laptops that fail "Workstations run a supported operating system" (CHB-42), with the same words.
    - Asked about E2E-LT-11, Polaris's device list gives the same answer.

    Worth knowing: the list shows many more "Out of support" laptops than the checks fail. The checks only judge laptops seen in the last 90 days. The other 231 were last seen 102 or more days ago, or are gone.

    **Couldn't check:** MP-23680 and the other ten need production. A red pill with its age, and out of support with no patch source, are only tested automatically.

    The Browser smoke passed on this build, as part of the deploy. (Corrected: this first said it hadn't. The cancelled 15:00 run was a duplicate.)

    Screenshots: ~/compass-uat/sajrxtp/COM-2554/
- id: 01M9THA2ST560TZB0AMVM18XH0
  author: Steve Vine
  at: 2026-12-14T15:04:03.130679Z
  text: |-
    Testing session, staging 373d116e2, 14 Dec: **Passed**.

    - E2E-LT-11: the pill is red and reads "Out of support". Hovering says "Windows 10 Pro 22H2: support ended 14 Oct 2025", then the missing patches, then when it was last seen.
    - The device window, Polaris, CHB-41 and CHB-42 give the same words.
    - The Patch status filter has "Out of support" (257 of 1,588). The first 50 rows all match, and none runs 24H2.
    - CHB-41 fails 30 of 50: 28 out of support, the same 28 CHB-42 fails, and 2 with overdue patches. MP-23680 is one of the 28.

    Not checked: the export, a Mac's pill, and the ten other laptops on production.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found by Steve on production (v0.47.0), 14 Dec 2026: MP-23680 runs Windows 11 21H2 and reads "Up to date".

## What's wrong
"Up to date" means no source lists a missing patch of a severity that counts. Windows 11 21H2 left support on 8 Oct 2024. No new patches come out for it, so none is ever missing. Automox lists two for MP-23680 (Twingate, and the Malicious Software Removal Tool), neither with a severity.

"Workstations run a supported operating system" (CHB-42) fails it, but the pill and "Workstations are patched" (CHB-41) say it's fine.

On 14 Dec, 11 laptops read "Up to date" on an unsupported version: MP-23680 (21H2), and on 23H2, which ended 10 Nov 2026, MP-35494, MP-48417, MP-53550, MP-62650, MP-63984, MP-69636, MP-7033, MP-80827, MPB-47485 and MPB-82989. Nine on 24H2 also fail CHB-42 and read "Up to date", but may only be failing because their edition isn't known (COM-2549).

## What people see
- **Patch status reads "Out of support", red.** Hovering says which version and when: "Windows 11 21H2: support ended 8 Oct 2024". Any missing patches are still listed underneath.
- It comes before every other patch status, so "Patches due" or "Patches overdue" doesn't hide it.
- It shows even when no source counts the laptop's patches, as the answer is already known.
- **CHB-41 "Workstations are patched"** fails the laptop, with the same words.
- The Patch status filter has "Out of support".
- Polaris, the device window and exports say the same.

## Done when
- [ ] The pill, its hover, the filter, the device window, the export, Polaris and CHB-41 all agree.
- [ ] It uses the same judgement as CHB-42, worked out in one place, so the two can't disagree.
- [ ] A laptop is never called out of support on a guess. If its edition isn't known and the editions end on different dates, it counts as out of support only once the last of them has ended (COM-2549).
- [ ] Macs, and anything else whose support Compass doesn't know, are unchanged.
- [ ] A laptop not seen lately shows its age, as the other red pills do.
- [ ] Tests: 21H2 with nothing missing; 23H2 Enterprise; 24H2 with no edition known; out of support with patches overdue; out of support with no patch source; a Mac.
- [ ] Staging has a fake laptop for it.

## Notes
- After COM-2548 and COM-2549: it needs one operating system per laptop and the edition rule.
- It may change the API (a new patch status). If so it joins the chain.
- Code: `patching()` in `core/inventory_device_answers.py`; `_support`, `_supported` and `_patched` in `core/checks/devices.py`.
- Extended Security Updates: no source says a laptop is enrolled, so a Windows 10 22H2 laptop that is would read "Out of support". CHB-42 does the same today.
