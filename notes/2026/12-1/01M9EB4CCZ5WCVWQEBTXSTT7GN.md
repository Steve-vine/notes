---
id: 01M9EB4CCZ5WCVWQEBTXSTT7GN
created: 2026-12-09T21:25:11.711736Z
updated: 2026-12-10T00:33:39.036156Z
type: task
title: 'Entra ID devices: suggest which technology asset a device belongs to (by name and serial number), link automatically when both fit one asset, list every link, and move or unlink one with a reason'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2494
sprint: sb9n123
assignee: steve
label:
- improvement
priority: medium
task_status: active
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
