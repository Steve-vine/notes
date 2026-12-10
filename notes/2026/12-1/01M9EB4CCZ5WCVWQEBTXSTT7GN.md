---
id: 01M9EB4CCZ5WCVWQEBTXSTT7GN
created: 2026-12-09T21:25:11.711736Z
updated: 2026-12-10T03:43:29.836985Z
type: task
title: 'Entra ID devices: suggest which technology asset a device belongs to (by name and serial number), link automatically when both fit one asset, list every link, and move or unlink one with a reason'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2494
sprint: sb9n123
comments:
- id: 01M9ER9SW4VPYE32EKMHDWDSNV
  author: Steve Vine
  at: 2026-12-10T01:15:20.836815Z
  text: |-
    PR #2491 (stacked on #2490, COM-2493): https://github.com/RootCause-IT/compass/pull/2491

    What's in it:
    - Inventory ▸ Devices: a new tab to the right of Technology assets.
      - Not linked (the default) gives each device up to three "Link to AST-n" suggestions, each saying why.
      - Linked shows the asset, How, Linked by and Linked.
      - Accept suggestions shows a preview first. Moving or unlinking a device needs a reason.
    - After each directory sync, Compass links a device by itself only when exactly one live asset with no device fits both its name and its serial number.
    - An asset's device picker shows the devices suggesting it at the top. Moving a device linked to another asset, or replacing the asset's own device, needs a reason.
    - Polaris can list devices with their suggestions and accept suggestions. Its link and unlink tools take a reason.

    Needs a grant in production: the read-only Intune permission DeviceManagementManagedDevices.Read.All, with admin consent, for serial numbers. Until it's granted, the tab says why serial numbers aren't read, devices are suggested by name only, and Compass links nothing by itself.

    Checks run before pushing:
    - Backend unit suite: 5,483 passed.
    - Device, directory sync and Polaris integration tests: 144 passed.
    - Frontend suite: 6,165 passed. One flowchart test timed out under load and passed when rerun on its own.
    - Lint and type checks are clean.
- id: 01M9F0RT25VJ8PT46YYZ5M8SKS
  author: Steve Vine
  at: 2026-12-10T03:43:21.156887Z
  text: |-
    Pre-UAT (Claude, staging ccc29f4b2, E2E Test Company): **Passed, with one defect fixed forward in COM-2505.**

    - Inventory ▸ Devices: the tab sits right of Technology assets. Not linked lists 1,593 desktops and laptops. Because staging has no Intune permission, a notice says serial numbers aren't available.
    - Suggestions: I made AST-85 "CND1335C81", named after a tenant device. The device then showed "Link to AST-85 CND1335C81: its name CND1335C81". On the asset's Entra ID device card, the picker shows "Suggested" at the top.
    - Linking from the tab worked. The Linked view showed AST-85, By hand, E2E Admin A, 10 Dec 2026.
    - Move to AST-86: an asset and a reason are both required. It's logged on both assets' History.
    - Unlink: a reason is required, and it's logged.
    - Accept suggestions: the preview read "1 device to link: CND1335C81 → AST-85", then "Suggestions accepted".

    Defect, now **COM-2505**: the link itself (by hand, by Accept, or by Compass) was only in Admin ▸ Activity, not on the asset's History. History showed a move "from AST-85" with no earlier line linking it there. The fix is in PR #2492.

    Note: devices whose OS reads "Unknown Unknown" are listed too.

    Couldn't check:
    - Compass linking by name and serial number: needs Intune serials, i.e. production with the Intune permission.
    - Moneypenny's own devices: production.
    - Polaris: needs the AI provider.

    Screenshots: ~/compass-uat/sb9n123/COM-2494/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 9 Dec. This applies the vulnerabilities matching model (COM-2484/2485) to Entra ID devices.

**Today:**
- A desktop or laptop asset is linked to its Entra ID device (so its Windows release stays current as installed software) **only by hand**: one at a time, from a picker on the asset, searching by name or a pasted device ID.
- Nothing is suggested, even though Entra holds each device's name and serial number.
- There's no list of links.
- Moving a device to another asset means unlinking it first. Re-linking an asset to a different device silently replaces the old link.

## What people see
**Automatic, when it's certain:** a device whose **name and serial number both fit one asset** (name = the asset's own name or an alias, capitals ignored; serial ignoring case and spaces) is linked by Compass after each directory read, recorded as "Compass: name and serial number". An asset already linked, or a device already linked, is never changed automatically.

**Suggestions:** a new **Devices** view in Inventory ▸ Technology (or a tab beside it, whichever fits the screen conventions) lists Entra desktops and laptops in the **standard list view**:
- **Not linked** (the default), each with up to three **"Link to AST-107 BadgeReaderWin11"** buttons, ranked:
  1. serial number
  2. own name
  3. alias
- **Linked**: each link with its asset, **How** (By hand, Compass automatically), linked by and on.
- Filters: Linked / Not linked, How, OS, Last sign-in.
- **Accept suggestions** for a selection, after a preview.

The asset's own picker also shows the suggestion at the top.

**Move and unlink, with a reason:**
- **Move to another asset** in one step, replacing "Unlink it there first".
- **Unlink** keeps today's behaviour: the release stays as an ordinary installation.
- **Re-linking an asset to a different device** now asks first, names the device it replaces, and needs a reason. It's no longer silent.

**Activity log:** automatic links, accepts, moves and unlinks each write a line with the reason. Compass's own links are recorded too; today sync changes aren't.

## Done when
- [ ] Automatic link on name and serial both fitting one asset, tested. Name only or serial only → a suggestion. Existing links are never changed automatically.
- [ ] Devices view in the standard list, with Not linked / Linked, ranked suggestions (serial → name → alias, up to three), and Accept suggestions with a preview.
- [ ] Move with a reason. Re-linking to a different device asks, names the old one and needs a reason. Unlink is unchanged.
- [ ] Activity lines for automatic, accept, move and unlink.
- [ ] Polaris can list devices with suggestions, link, move and unlink with a reason.
- [ ] On production: Moneypenny's desktop and laptop assets that match a device by name and serial link themselves after the next directory read. The rest show suggestions.

## Notes (implementation)
- `core/inventory_devices.py` (search, link, unlink), `models/technology_asset_device.py` (one device per asset, one asset per device per company, keyed on lower-case deviceId), `api/v1/containers.py` (~456–795: search_entra_devices, link_entra_device).
- The automatic pass runs after `directory_sync`. Add how it was linked to `TechnologyAssetDevice`.
- **Amends ADR 0108** (the 2026-11-13 amendment, §7: sync changes now recorded). Write the amendment.
- Reuse the shared name/alias/serial key helpers from the Inventory task.
- **On the chain** (migration, API). After the Inventory Discovered task.
