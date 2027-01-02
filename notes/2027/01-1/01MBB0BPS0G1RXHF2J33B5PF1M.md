---
id: 01MBB0BPS0G1RXHF2J33B5PF1M
created: 2027-01-02T10:50:37.728365Z
updated: 2027-01-02T13:42:12.416764Z
type: task
title: 'Devices: searching for a laptop''s old name finds it'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2852
sprint: svc4rgm
comments:
- id: 01MBB4D7K79W70286X2WVYEXWX
  author: Steve Vine
  at: 2027-01-02T12:01:22.023301Z
  text: |-
    Merged: PR #2823.

    **What changed**
    - Searching Inventory ▸ Devices for a laptop's old name finds it. When only an old name matched, the row says "Was MP-58622".
    - Merge with another device finds it the same way.
    - Polaris finds it too, and says which old name matched. It now also searches the names a device's sources give it, as the screen does.
    - If Polaris is asked to merge or split by an old name, it changes nothing and says which device had that name.
    - Counts and joining are unchanged.

    **Checked:** tests for the list, the window and Polaris; type-check and lint clean; full CI run on the PR.
- id: 01MBB5SHZ4J3VN3BFMRY91ME7X
  author: Steve Vine
  at: 2027-01-02T12:25:34.436367Z
  text: |-
    Pre-UAT on staging (cbef9d0a4): **Polaris passed; couldn't check on screen**

    - Polaris, in Test Company: searching devices for "mp-31221" finds MP-95107 (DEV-1023) and says MP-31221 is the old name that matched.
    - On screen: E2E Test Company's only replaced record has the same name as its device, so it can't show a "Was …" line. The automated tests cover the list and the merge window.

    **For Steve:** in Test Company, search Inventory ▸ Devices for MP-31221. It should show MP-95107 with "Was MP-31221". MP-81700 should show MP-73963.
- id: 01MBBA5W602VJM8RHH2NXJHP03
  author: Steve Vine
  at: 2027-01-02T13:42:12.416608Z
  text: 'Production on v0.75.0, 2 Jan: Polaris **passed.** Searching for MP-58622 finds MP-53774 (DEV-1883) and says which old name matched.'
assignee: steve
label:
- improvement
priority: low
task_status: review
---
## Why
When a laptop is rebuilt under a new name, its old record is kept under the device's Sources as "Replaced by a newer record", with its old name. Searching Inventory ▸ Devices for that old name finds nothing, so the laptop looks as if Compass doesn't have it. Seen on production, 2 Jan 2027: MP-58622 is an old name of MP-53774 (DEV-1883).

## What people should see
- Searching Devices for an old name finds the laptop under its current name.
- When only an old name matched, the row says why, such as "Was MP-58622", so the result makes sense.
- The same search in the window for picking a device (Same device) finds it too.
- Polaris finds a device by an old name as well, and says which old name matched.
- An old name changes nothing else: no counts, no joining of devices.

## Technical
- `app/frontend/src/inventory/devices/DevicesTab.tsx` (~331) matches the device's name, serial number, user and `sources[].name`, but not `replaced[].name`. The search in `FleetParts.tsx` (~316) is the same.
- `assistant/tools/inventory_technology.py` `inventory_list_devices` matches only the device's own name, not its sources' names. `_fleet_row` lists replaced records without their names: add the name.

## Done when
- Tests cover the list, the picker and the assistant's tool, each finding a device by a replaced record's name.
- On staging, searching a replaced record's name shows the laptop with its old name given.

Related: COM-2851 (Vulnerabilities leaves out replaced records), COM-2550.
