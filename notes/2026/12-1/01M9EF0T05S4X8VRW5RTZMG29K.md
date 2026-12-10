---
id: 01M9EF0T05S4X8VRW5RTZMG29K
created: 2026-12-09T22:33:08.869551Z
updated: 2026-12-10T11:32:56.91416Z
type: task
title: 'Devices moves to Inventory, right of Technology assets: one company''s devices, a Kind column (Workstation by default), and COM-2494''s links to assets on the same tab'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2496
sprint: sajrxtp
blocked_by:
- 01M9EEWQ66FF55QN9C6SHH646P
- 01M9EB4CCZ5WCVWQEBTXSTT7GN
comments:
- id: 01M9EY11A2CGNG5ATHVXV44RX7
  author: Steve Vine
  at: 2026-12-10T02:55:24.993879Z
  text: |-
    COM-2494 has merged to main (PR #2491, commit ccc29f4b2), so this task can start. The Sprint 140 coding session has ended, so this note is the handover.

    API, as agreed:
    - GET /api/v1/inventory-device-links?company_id=…&device_ids=…&state=linked|not_linked&suggesting=<asset id>
    - It returns { items, linked, not_linked, serials_unavailable, serials_read_at }.
    - items is a list. Each item has: device_id, name, operating_system, os_version, windows, serial_number, last_sign_in, is_managed, link, suggestions.
      - link is { asset, how: person|name_and_serial|before, linked_by, linked_at }, or null.
      - suggestions is a list of up to three { asset, why }, most likely first.
    - Writes (POST, need the register permission): /link (reason when moving a device or replacing an asset's own one), /move (reason), /unlink (reason), /accept (preview true/false).

    Frontend, in src/inventory/devices/:
    - deviceLinkHooks.ts has useDeviceLinks(companyId, deviceIds?) and the link, move, unlink and accept hooks.
    - DeviceLinkParts.tsx holds three separate components this task can mount: DeviceSuggestionButtons, AcceptDeviceSuggestionsModal and DeviceChangeModal (move or unlink).
    - DevicesTab.tsx is the tab at /inventory?tab=devices, to the right of Technology assets. It shows the whole tenant's devices for now; this task scopes it to one company.

    The new migration is 1020_device_link_how.

    Serial numbers come from Intune and need DeviceManagementManagedDevices.Read.All. Without it, suggestions come from names only and nothing is linked automatically.
assignee: steve
label:
- feature
priority: medium
task_status: active
---
ADR 0195 §1–§2. Steve, 9 Dec: move the Devices tab from Access Control to Inventory, to the right of Technology assets.

## What people see
- **Inventory ▸ Devices**, between Technology assets and Data assets. Access Control no longer has a Devices tab. The old address opens the new one, so bookmarks and links keep working.
- **One company's devices.** A company switches on **Devices from the directory** in its discovery settings, beside "Servers from the directory", with the same right. For Moneypenny, the only company on the tenant, that's every device. Where several companies share a tenant, each names the Entra ID device groups that are its own. A device in none is counted in the settings ("41 devices belong to no company").
- **A Kind column and filter:** Workstation, Server, Mobile, Other. The default view is Workstations. Server uses ADR 0108 §3's rule. Mobile covers phones and tablets. Other covers printers and unknown devices. The existing filters stay: enabled, managed, compliant, OS and search.
- **Linked asset.** COM-2494's view (linked or not linked, ranked "Link to AST-n" suggestions, Accept suggestions, move or unlink with a reason) is on this tab as a **Linked asset** column and filter, not a second list. If COM-2494 has already built a separate Devices view under Technology, it becomes this tab.
- **Access keeps its uses.** Devices in a group, in the Access Graph and in the Non-compliant devices and Personal devices reports still open the device pop-up, which now links to the device on Inventory ▸ Devices. Extra fields on devices are still defined under Access Control ▸ Admin and still show on the device.
- **Who sees it:** anyone who can see Inventory. *Steve's open call (ADR 0195, Calls):* if he chooses so, the built-in Access Manager, Engineer and Reviewer roles also get View the inventory in this task.
- **Polaris:** Inventory tools list and read devices on this tab. The Access tools for devices stay for people who see devices only through Access, and their links go to the new address.

## Done when
- [ ] The tab sits right of Technology assets. Its old address goes to it. Access Control has no Devices tab.
- [ ] Devices from the directory is a company setting; one company takes all; several companies by device groups; unclaimed devices are counted.
- [ ] Kind column and filter, defaulting to Workstations.
- [ ] COM-2494's linking appears as the Linked asset column and filter on this tab.
- [ ] A group's devices, the Access Graph and the two device reports still open the pop-up, and it links to the new tab.
- [ ] Polaris inventory tools for devices; the access tools' links point to the new address.
- [ ] Browser smoke crawls the new tab; Access Control's tab list test updated.

## Notes (implementation)
- Frontend: `access/AccessControlPage.tsx:71` (remove from TABS); `App.tsx:880` (route → redirect to `/inventory?tab=devices`); `pages/InventoryPage.tsx:132-136,168-178` (add `devices` after `technology`); move `access/DevicesPage.tsx` under `inventory/` (keep `DeviceDetailModal`/`AccessPopup` in Access); `components/trailRoutes.ts:228`; `screen-conventions.test.ts:345` (TAB_PANELS); tests `AccessControlPage.test.tsx`, `DevicesPage.test.tsx`, `AccessGraphPage.test.tsx:231,276`.
- Backend: `DirectoryDevice` has no company. Add a device→company rule (setting on the company's directory discovery, device groups via `directory_group_device_members`). New inventory-gated device routes (company-scoped); `/directory/devices*` stay for Access (`require_access_view`). `assistant/tools/access_entra.py:70` `_DEVICES_LINK`; Polaris place mapping `polaris/place.ts` + `core/polaris/tools.py:31-35` (section → prefix) — add `inventory_list_devices` / `inventory_get_device`.
- Amends ADR 0108 §3 and its COM-1762 amendment (write the amendment notes in 0108 pointing to 0195).
- **On the chain** (migration + API). Blocked by COM-2494 (sprint 139) and Steve accepting ADR 0195.
