---
id: 01MA2HHPWPYDMHV4SM9XNH7AM0
created: 2026-12-17T17:42:08.534586Z
updated: 2026-12-17T18:13:29.336608Z
type: task
title: A technology asset that is also listed under Devices takes its operating system and release from there, and says when the two disagree
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2604
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
Found by Steve testing Inventory on production (v0.51.0), 2026-12-17, from a Windows 11 Pro software entry with no version.

## What's wrong
Some technology assets are Windows 10 or 11 machines, such as a door access PC. Inventory ▸ Devices knows exactly what they run, but the asset's own page doesn't use it:

| Technology asset | The asset said | Devices says |
|---|---|---|
| AST-58 MPWXNet2 | Windows 11 Pro, no release | DEV-10: Windows 11 **Enterprise** 26H2 |
| AST-86 MPWXBMS | Windows 11 Pro, no release | DEV-822: Windows 11 Pro 26H2 |

- With no release there are no support dates, and a wrong edition goes unnoticed.
- The release is only read when someone links the asset to its **Entra ID device**. None are linked on production, and MPWXBMS isn't in Entra ID: only Automox and SentinelOne report it.
- Both assets' specifications read "Not known" throughout, while Devices has the serial number, build and last seen.

Both were corrected by hand on production on 2026-12-17.

## What people see after the fix
- **An asset can be linked to its device whatever reports it**, not only an Entra ID one. The asset's page offers the likely device ("MPWXBMS is also DEV-822. Link them?") for a person to confirm.
- Compass links the two itself only where it's certain, by the same rule as today: name and serial number both fit one asset.
- **Once linked,** the asset's operating system, edition and release come from the device and stay current, with support dates. The Specification fills in from the device too, each value saying where it came from.
- **Where a person typed something different,** Compass doesn't overwrite it. It waits for **Update** or **Discard**: "Devices says Windows 11 Enterprise 26H2; this asset says Windows 11 Pro".
- The device's window names the technology asset it's linked to.
- Unlinking keeps the last operating system and stops updating it.

## Done when
- [ ] An asset can be linked to a device that isn't in Entra ID
- [ ] A likely device is offered on the asset's page, and nothing is linked on name alone without a person
- [ ] A linked asset shows the device's edition and release, with support dates, and follows it to the next release
- [ ] An edition that disagrees waits for Update or Discard; the device's edition is never replaced by the typed one
- [ ] The Specification shows the device's serial number, build and last seen, each with its source
- [ ] Existing Entra ID links carry on working
- [ ] A server is unaffected: servers are never Devices

## Notes
- Today: `core/inventory_devices.py` (`link`, `follow`, `edition_for`) and `models/technology_asset_device.py`, which hold an Entra ID device. `edition_for` takes the edition from the typed software first, so linking MPWXNet2 would have kept the wrong "Pro". The device's own edition should win where a source gives one.
- The settled reading per device is in `core/inventory_device_systems.py`.
- **Don't bring back what COM-2561 removed:** no linking on the Devices tab. This is on the technology asset's page.
- Build with or after COM-2603 (device operating systems in Software), so both use one register entry per release.
- BadgeReaderWin11 (AST-107) isn't under Devices by that name, so it stays on "Windows 11 Pro" with no version. A person needs to check it.
- Likely on the chain: the link has to hold a device that isn't an Entra ID one. Amends ADR 0108 (COM-1762's amendment).
