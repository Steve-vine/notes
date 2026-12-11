---
id: 01M9K0NER1SA9XH70NCFKKF7TK
created: 2026-12-11T16:58:28.993187Z
updated: 2026-12-11T17:25:13.313075Z
type: task
title: 'One device window: the sources list, merge and split, failing checks and installed software move into the device''s own window, and the separate sources window goes'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2536
sprint: sajrxtp
blocked_by:
- 01M9K0CHQMS74KGH7J6WDVD04K
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
Raised by Steve, 11 Dec 2026, on production. Follows COM-2535 (one Device details box), which reshapes the same window; build on it.

## What's wrong
Inventory ▸ Devices opens two different windows for one device:
- **The device window**, from the device's name: Entra ID's facts (IDs, trust type, registered, last sign-in, owners, groups, extra fields) and the feeds' answers.
- **The sources window**, from the source pills. It holds:
  - the badges "Gone from every source", "Deleted in Entra ID" and "Disabled in Entra ID";
  - "This is a server…" and "Merge with another device…";
  - the Sources table (source, name there, how it joined, last seen, Split off…);
  - "Fails these checks", the disagreements and the per-source answers;
  - the installed software.

You have to know which pill opens what. Merging, as Steve found with MP-13560, isn't where you'd look for it.

## What people see after this
**One device window**, whether you click the name or the pills. Top to bottom:
1. **Header:** the device's name, its badges, and its actions. "Merge with another device…" and "This is a server…" (when it has an Entra ID device) are for people who can manage the Inventory register, as today.
2. **Device details** (COM-2535): one box, with each answer badged by its sources.
3. **Fails these checks**, each linked to its check, as today.
4. **Sources:** the table as it is today, with Split off… on each row for Inventory managers when there's more than one source.
5. **Entra ID** (only when the device has one): object and device IDs, trust type, registered, last sign-in, registered owners, groups, Azure Portal link, extra fields, as today.
6. **Installed software**, as today.

**Devices with no Entra ID device** (only feeds have seen them) get the same window without the Entra ID section.

**After a merge**, the window shows the device that stayed, as the sources window does today. **After a split**, it stays on this device, and the split-off source becomes its own device.

**Links keep working:**
- A check's item links, and any saved `?ddevice=` address, open the one window.
- `?device=` from Access opens it too.

**Access ▸ Devices** opens the same window. People without Inventory access see only what they see today: the Entra ID facts, owners, groups and extra fields. Device details, Sources, failing checks, merge/split and software are for people who can see Inventory, as the Sources section is today.

The sources window is removed.

## Rules
- Display and placement only. Merge, split, "This is a server…" and "Not the same" behave exactly as now, with the same permissions and reasons, recorded in Activity.
- Screen conventions (brief/information-architecture.md): section titles and cards as other windows; badges never truncate.

## Done when
- [ ] Clicking a device's name or its source pills opens the same window. The sources window no longer exists.
- [ ] The window has, in order: header badges and actions, Device details, Fails these checks, Sources with Split off…, Entra ID (when it has one), Installed software.
- [ ] A feeds-only device opens the window without the Entra ID section.
- [ ] Merge from the header shows the kept device afterwards. Split off from the Sources table leaves this window on this device.
- [ ] `?ddevice=` and `?device=` links (from check items and Access) open it.
- [ ] From Access ▸ Devices, someone without Inventory access sees only the Entra ID parts.
- [ ] Tests (DevicesTab, DeviceDetailModal, FleetParts): name and pills open one window; feeds-only device; merge and split from the window; permission gating for Access-only viewers; old links.
- [ ] Staging: E2E-LT-09 and an Entra-only device, as E2E Admin A and as an Access-only test account.

## Notes
- Independent if frontend only. Do it after COM-2535 (blocked by it), as both change the same window.