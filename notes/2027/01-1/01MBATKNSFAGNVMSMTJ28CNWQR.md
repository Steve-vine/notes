---
id: 01MBATKNSFAGNVMSMTJ28CNWQR
created: 2027-01-02T09:10:07.40714Z
updated: 2027-01-02T11:41:37.610118Z
type: task
title: 'Technology assets: a server linked to its Entra ID device is recorded as running Windows 10 or 11'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2845
sprint: svc4rgm
comments:
- id: 01MBAX2KJ6A7MR7DRE9JEV4G82
  author: Steve Vine
  at: 2027-01-02T09:53:13.798683Z
  text: |-
    Done in PR #2813, merged to main 2 Jan 2027 (not yet on staging).

    A server joined to an Entra ID device no longer takes that device's word for its operating system. Where the machines on the asset say Windows Server, the device's "Windows 10/11", edition and related suggestion are ignored, and anything recorded that way before is cleared on the next read. Servers never show as "differing" from their device for this reason.

    The same PR fixes a software import test whose support date (1 Jan 2027) had passed: it had begun failing for every PR.
- id: 01MBB392YAPV9XKMYZG118NKXM
  author: Steve Vine
  at: 2027-01-02T11:41:37.609926Z
  text: |-
    Pre-UAT on staging (28e87d0a5): **Couldn't check**

    It needs a real server linked to its Entra ID device, with the device saying Windows 10 or 11. E2E Test Company has no directory devices of its own.

    **For Steve:** on production after the release and the next device read, a server that had both Windows Server and Windows 10 or 11 recorded should keep only Windows Server, and stay linked to its device. The automated tests cover it.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found on production, 2 Jan 2027 (v0.74.0), trying to remove Windows 11 24H2 from the Exchange server.

## What's wrong
Entra ID's record of a server says only "Windows" and a build number. Windows client and Windows Server share some builds (26100 is both Windows 11 24H2 and Windows Server 2025), and Compass reads it as the client. It keeps that on the linked asset, although the server agent and Active Directory both say Windows Server. Three servers on production:

| Asset | Kept from the device | What it runs |
|---|---|---|
| AST-177 mpwxexchange | Windows 11 24H2 (SFT-130) | Windows Server 2025 Standard |
| AST-171 mpwxscript | Windows 10 (SFT-137) | Windows Server 2019 Datacenter |
| AST-46 MPWXVeeamBR | Windows 10 (SFT-137) | Windows Server 2022 Standard |

On AST-177 the Operating system tile shows Windows 11 24H2 too. The entry can't be removed: Compass says to split the device off (Not the same machine), which would be untrue.

## To do
1. Where the server itself, Active Directory or a cloud says an asset runs Windows Server, its linked device never gives it an operating system: none is kept, and the tile shows the server's own.
2. Entries already kept wrongly clear by themselves the next time devices are read. The device stays linked.

## Know before
- The code is `follow`, `runs` and `_installs` in `core/inventory_devices.py`; the tile is in `core/inventory_specification.py`. An entry kept from a device has `from_entra_device` set.
- AST-46 also has Windows Server 2022 recorded, which must stay.
- AST-86 MPWXBMS and AST-58 MPWXNet2 have Windows 11 26H2 kept from their devices, and no discovered record says Windows Server. They must not change.
- Missing patches on AST-177 are already judged as Windows Server.

## Done when
- The three assets no longer list Windows 10 or 11, and their Operating system tile says Windows Server.
- Their devices are still linked.
- A real Windows 10 or 11 machine linked to its device keeps its operating system as now.