---
id: 01M9K0NER1SA9XH70NCFKKF7TK
created: 2026-12-11T16:58:28.993187Z
updated: 2026-12-11T18:38:29.929391Z
type: task
title: 'One device window: the sources list, merge and split, failing checks and installed software move into the device''s own window, and the separate sources window goes'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2536
sprint: sajrxtp
blocked_by:
- 01M9K0CHQMS74KGH7J6WDVD04K
comments:
- id: 01M9K4F02DVTMTAX81TNTM83S6
  author: Steve Vine
  at: 2026-12-11T18:04:51.661296Z
  text: |-
    Merged in PR #2527 (2e778eb90). It's front end only.
    - **One window:** the device's name and its source pills both link to the same ?ddevice= address. Access ▸ Devices, a device inside a group, and the access graph open the same window.
    - **Title bar:** shows the device's name, and "Device details" is only the box inside. After a merge it shows the device that stayed.
    - **Header for people who can see Inventory:** the device's own badges plus the actions. Entra ID's managed and compliant answers sit in Device details with an Entra ID badge, not as header pills. People without Inventory keep Entra ID's enabled, managed and compliant pills in the header, as before.
    - **Access-only viewers:** see the Entra ID section only: IDs, trust type, registered, last sign-in, owners, groups, Open in Azure Portal and extra fields. The window never asks Inventory for its device list on their behalf, and a test checks that.
    - **Azure Portal link:** moved from a header icon to an "Open in Azure Portal" button in the Entra ID section.
    - **"This is a server…":** closes the window wherever it's used, now including Access.
    - **Sections:** Fails these checks, Sources, Entra ID and Installed software are foldable like other windows. Owners and groups sit inside Entra ID.
    - **Split:** now stays on this device instead of closing the window. FleetDeviceModal is removed.
    - **Tests:** vitest over Inventory, Access and the screen conventions, 1,148 passing. One CI fix: semgrep blocked a test that built a RegExp from a variable, so it now uses a function matcher.
    Staging check to follow.
- id: 01M9K63QS9WKTQH37A7X45HXZE
  author: Steve Vine
  at: 2026-12-11T18:33:39.881509Z
  text: |-
    Staging check: **Passed** on 2e778eb90.
    - **As E2E Admin A:**
      - In Inventory ▸ Devices, E2E-LT-10's name and its source pills link to the same ?ddevice= address. The title bar reads E2E-LT-10.
      - Order: Merge with another device…, Device details, Fails these checks (CHB-39 linked), Sources (3 rows, each with Split off…), Installed software.
      - It's a feeds-only device, so there's no Entra ID section.
      - E2E-LT-09, opened from its pills, gives the same window.
      - MAC-00001 (an Entra ID device), opened from its Entra ID pill, shows This is a server… and Merge…, then Device details, Fails these checks, Sources, and Entra ID (Object/Device ID, trust type, registered, last sign-in, Open in Azure Portal, Registered owners, Groups).
    - **As E2E Access Manager (no Inventory access):**
      - Access ▸ Groups ▸ Intune.Devices.macOS ▸ MAC-00001 opens the window, titled MAC-00001.
      - It shows the Enabled / Managed / Not compliant pills, the operating system and the Entra ID section only.
      - No Device details, Sources, failing checks, merge, server action or software.
    - **Something I noticed (not from this task):** for someone without Inventory access, an old Access ▸ Devices address (/access/devices?device=…) redirects to Inventory ▸ Devices and lands on "You need permission to view the inventory", not on the device. That redirect came with ADR 0195's move of Devices to Inventory, before this task. ?ddevice= and ?device= on Inventory open the window for people who can see Inventory.
    Merge and split weren't exercised on staging, to leave the fake devices as the testing session expects them; the tests cover both.
    Screenshots: ~/compass-uat/sajrxtp/COM-2536/.
- id: 01M9K6CK198BMP4JVKCVHY9GXC
  author: Steve Vine
  at: 2026-12-11T18:38:29.929152Z
  text: |-
    Pre-UAT (testing session), 11 Dec 18:37, staging 2e778eb90: **Passed**.

    **As E2E Admin A** (Inventory ▸ Devices):
    - E2E-LT-09's name link and its "Fake SentinelOne" source pill both go to the same ?ddevice= address.
    - E2E-LT-10 (feeds only), opened from its name. The title bar reads E2E-LT-10. Order:
      1. Merge with another device…
      2. Device details
      3. Fails these checks (CHB-39, linked)
      4. Sources (3 rows, each with Split off…)
      5. Installed software (7-Zip, Chrome)
      - No Entra ID section.
    - E2E-LT-09 (Automox + Intune), opened by address: Merge…, Device details, Fails these checks (CHB-40), Sources (2, Split off…), Installed software (2).
    - DESKTOP-DFCRA8P (Entra ID only), opened by address:
      - This is a server… and Merge with another device…, then Device details, then Sources (1 row, no Split off, as there's one source).
      - Then **Entra ID**: Open in Azure Portal, Object ID, trust type, registered, last sign-in, Registered owners (Robert Cruz), Groups (4).
      - No Fails these checks, as it fails none, and no software section.

    **As E2E Access Manager (no Inventory):**
    - Access ▸ Groups ▸ Intune.Devices.macOS ▸ MAC-00001 opens a window titled MAC-00001.
    - It shows the Enabled / Unmanaged / Not compliant pills and MacOS 26.2.0, then the Entra ID section only: Object ID, Device ID, trust type, registered 27 Jan 2026, last sign-in, Open in Azure Portal, Registered owners (Mike McCoole), Groups (Intune.Devices.macOS).
    - No Device details, Sources, failing checks, merge, server action or software.

    Merge and split weren't exercised, to keep the fake devices as they are; tests cover them.

    Screenshots: ~/compass-uat/sajrxtp/COM-2536/com2536-entra-device-window.png and com2536-access-manager-mac00001.png.
assignee: steve
label:
- improvement
priority: medium
task_status: review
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
- [x] Clicking a device's name or its source pills opens the same window. The sources window no longer exists.
- [x] The window has, in order: header badges and actions, Device details, Fails these checks, Sources with Split off…, Entra ID (when it has one), Installed software.
- [x] A feeds-only device opens the window without the Entra ID section.
- [x] Merge from the header shows the kept device afterwards. Split off from the Sources table leaves this window on this device.
- [x] `?ddevice=` and `?device=` links (from check items and Access) open it.
- [x] From Access ▸ Devices, someone without Inventory access sees only the Entra ID parts.
- [x] Tests (DevicesTab, DeviceDetailModal, FleetParts): name and pills open one window; feeds-only device; merge and split from the window; permission gating for Access-only viewers; old links.
- [ ] Staging: E2E-LT-09 and an Entra-only device, as E2E Admin A and as an Access-only test account.

## Notes
- Independent if frontend only. Do it after COM-2535 (blocked by it), as both change the same window.