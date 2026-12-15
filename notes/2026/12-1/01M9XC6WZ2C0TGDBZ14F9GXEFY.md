---
id: 01M9XC6WZ2C0TGDBZ14F9GXEFY
created: 2026-12-15T17:32:39.266486Z
updated: 2026-12-15T17:51:36.741504Z
type: task
title: 'Devices: every device has a reference, DEV-n, shown first in the list, in its window, and found by search and Polaris'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2562
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
Found by Steve testing Technology Assets, 15 Dec 2026.

## What's wrong
Technology assets (AST-n), Data assets (DAT-n) and Software assets (SFT-n) each have a reference. A device on Inventory › Devices has none, so it can only be named by its computer name, which can change, repeat or be shared by two records until they're merged.

## What people see
- Every device has a reference **DEV-n** (three letters, a dash, a number, no padding, as every other Compass reference).
- **Devices list:** a **Ref** column first, before Name, sortable, as Ref is on Technology assets. The search box finds a device by its reference ("DEV-412" or "412").
- **Device window:** the reference by the device's name in its header.
- **Global search** and the address bar: DEV-412 opens that device's window on the Devices tab.
- **Polaris** gives and accepts the reference for devices, alongside the name.
- Where a device is listed elsewhere (a check's failing devices, a software asset's "On" devices, a vulnerability's devices), its reference shows by its name.

### How numbers behave
- Existing devices are numbered once, in the order Compass first saw them (oldest DEV-1). New devices take the next number as they arrive.
- Numbers run across the whole of Compass (as AST does): never reused and never renumbered, so DEV-412 means one device anywhere it's quoted.
- A device that's **gone** from every source keeps its number.
- **Merge:** the device kept keeps its number. The other device's number then opens the kept device, and Activity says which numbers were merged.
- **Split:** the device split off gets a new number; the original keeps its own.
- **Mark as a server:** the device keeps its number while it's in Discovered. If it becomes a technology asset, that asset gets its own AST number as usual.

## Done when
- [ ] Every device on production and staging has a DEV number after the upgrade, in first-seen order, with none missing or repeated.
- [ ] New devices from a feed or the directory get the next number.
- [ ] Ref column (first, sortable, in the column picker), device window header, list search, global search and Polaris all show or find it.
- [ ] Merge keeps the kept device's number and the other number still opens it; split gives a new number; a gone device keeps its number.
- [ ] DEV is added to Compass's own reserved prefixes, so no register can take it.
- [ ] A restore keeps device numbers ahead (no number handed out twice after a restore). If a counter table is used, the restore tests cover it.
- [ ] Tests for numbering existing devices, a new device, merge, split, search by reference, and a restore.

## Notes
- **On the chain**: a migration (a number on each device, numbering what's there) and API changes (`ref` on fleet devices and wherever a device is returned). Regenerate the OpenAPI types.
- Checked 15 Dec: no register on production or staging uses DEV (active registers; check archived ones too before reserving it).
- Code: `models/fleet_device.py` (`FleetDevice` has only id and company today); number like `models/container.py` (`CONTAINER_REF_PREFIX`, a deployment-wide sequence; the API derives `ref` from `number`); `core/registers/prefixes.py` `RESERVED_PREFIXES`; `api/v1/inventory_fleet.py`; `inventory/devices/DevicesTab.tsx` and `FleetParts.tsx` (the window); merge and split in the fleet device code. Restore: `core/backups/shadow.py` `keep_counters_ahead` finds any `last_number` table; a sequence must be kept ahead the way AST's is.
- Touches the Devices columns alongside COM-2560 and COM-2561 (front end); this one should merge first, as it's on the chain.
