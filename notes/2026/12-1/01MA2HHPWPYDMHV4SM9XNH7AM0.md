---
id: 01MA2HHPWPYDMHV4SM9XNH7AM0
created: 2026-12-17T17:42:08.534586Z
updated: 2026-12-17T22:58:45.986865Z
type: task
title: A technology asset that is also listed under Devices takes its operating system and release from there, and says when the two disagree
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2604
sprint: szastez
comments:
- id: 01MA2SKT8Q2904QTYSDRSK53GB
  author: Steve Vine
  at: 2026-12-17T20:03:06.133708Z
  text: |-
    Done. Merged in PR #2594 (8a71bfff4). Not on staging yet: it goes with the rest of this batch.

    What changed
    - A technology asset now follows its device whatever reports the device, not only Entra. Links already made through Entra carry on as they were.
    - Where no device is linked, the asset offers the likely ones. A name alone never links by itself. The same name and the same serial number together do, and that is now also checked after a Collection feed runs.
    - Where the asset has a typed operating system that differs from the device's, the new one waits on the asset for Update or Discard. A typed entry that only says less (for example "Windows 11 Enterprise" with no release) is filled in without asking.
    - macOS devices are followed too.
    - When two devices are merged, the asset stays linked to the one that is kept.
    - Servers are unaffected.
    - Polaris's link and unlink tools take any device.

    Technical: migration 1045. ADR 0108 amended.
- id: 01MA33NF324GBZ8F3HXQYTP840
  author: Steve Vine
  at: 2026-12-17T22:58:45.986599Z
  text: |-
    Pre-UAT: Passed on staging, E2E Test Company, 17 Dec 2026. First tested on 0cfe80ff2; its fix-forward COM-2608 was checked on 4e41ec407.

    1. Made a test asset AST-95 named E2E-LT-03, after a laptop that only the fake Automox, Intune and SentinelOne report (not Entra ID). Its page offered "Likely device: E2E-LT-03 (DEV-990)" and linked nothing by itself.
    2. Gave the asset Windows 11 Pro 26H2 by hand, then linked it. The device says Windows 11 Enterprise 23H2, so the asset kept its own value, and Waiting updates said: "Devices says Windows 11 Enterprise 23H2; this asset says Windows 11 Pro 26H2", with Update and Discard.
    3. Update: the asset now shows Windows 11 Enterprise 23H2, Out of support, "from its device DEV-990". Its software changed to SFT-55 Windows 11 Enterprise 23H2, the same entry the other 4 devices on that release use, and the activity log says it came from the device.
    4. The Specification fills in the device's build, first and last seen, with each source. Make, model and serial number didn't show, because the asset had no Form recorded; COM-2608 fixed that and it now shows Lenovo, ThinkPad T14 Gen 5, E2EX0003.
    5. The device's own window names "Technology asset AST-95 · E2E-LT-03".
    6. Unlink kept the last operating system, read "entered" again, and offered the device to link again.
    7. The Entra link made earlier on AST-64 still works: Windows 11 Pro 26H2 with its support dates.

    AST-95 is left linked as test data.

    Screenshots: ~/compass-uat/sprint-141/COM-2604/
assignee: steve
label:
- improvement
priority: medium
task_status: review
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
