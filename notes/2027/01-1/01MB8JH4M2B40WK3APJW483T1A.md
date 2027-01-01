---
id: 01MB8JH4M2B40WK3APJW483T1A
created: 2027-01-01T12:10:26.818837Z
updated: 2027-01-01T12:10:39.532365Z
type: task
title: 'Devices: no "last seen 739981 days ago", no Up to date for a device that never reported, and a decommissioned server isn''t shown as a Windows 10 workstation'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2824
sprint: svc4rgm
assignee: steve
label:
- bug
priority: low
task_status: backlog
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent. Few devices each.

## What's wrong
1. **"Last seen 739981 days ago"**: DEV-968, 1015, 1070, 1073, 1074, 1075. The source sends year 1 for "never". `core/feeds/mapping.py` `as_date` and `core/feeds/devices.py` should read it as no date, as grace dates already do (`_NO_YEAR`).
2. **Up to date without ever reporting**: DEV-2128. An empty patch list from a device that never checked in counts as none missing. It should read Unknown.
3. **A server as a workstation**: DEV-1387 is build 20348 (Windows Server 2022) but reads as a Windows 10 workstation, and AST-46, decommissioned, then reads as out-of-support Windows 10. `inventory_entra_servers.py` ignores decommissioned assets, and `discovery/os_names.py` `windows_client` calls any unknown build under 22000 "Windows 10". Server builds must never read as Windows 10.
4. **Printers in red**: 17 read No EDR and Unmanaged because their system isn't recognised. An unrecognised system isn't expected to have either.
5. **DEV-1713** is a Windows 10 PC listed as Other, as its system reads only "10.0.19045.2846".

## Done when
- Each device above reads correctly, and each case has a test.