---
id: 01M9EF2HPSDQTYB426R3PHHAQC
created: 2026-12-09T22:34:05.913645Z
updated: 2026-12-10T17:30:51.630182Z
type: task
title: 'Software found on devices rolls up into the Software register: once per title with a device count and versions, never once per laptop, feeding the Security Feed and support'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2501
sprint: sajrxtp
blocked_by:
- 01M9EF27M85P066DG10G7C7ZXN
comments:
- id: 01M9G7ZSMVZRPN44XMB3WEKK0G
  author: Steve Vine
  at: 2026-12-10T15:08:44.571586Z
  text: |-
    PR #2502 (auto-merge on, migration 1024 + API).
    - A general "records" slot kind: a list in each item kept as entries, each field a rule read from one entry, with optional `where` conditions (to keep installed packages out of a list that also holds missing patches). The Devices area gains Installed software (name required, version, publisher). No service named anywhere.
    - Per-sighting software table, normalised as a server's, rewritten only when a list changes (digest). Empty list = nothing installed; no list = doesn't say.
    - Discovered ▸ Software: each title once, "on N devices", versions; its window lists the devices. Rules, matching and suggestions read the same grouping.
    - Register entry: Installed on N devices with the list; devices deploy it. Security Feed: devices among the entry's systems, each at its own version.
    - Device window lists its software. Feed form edits records slots. Polaris: inventory_find_devices_with_software, inventory_list_device_software; feed drafting knows the slot.
    - Tests: unit (records slot), integration (roll-up, uninstall, entry, exposure, device list) and a ~1,200 devices × 150 titles run through follow-on reads, inside the per-read limits (~2 min locally).
    Staging tick waits for the deploy: the fake Intune feed then gains the detectedApps follow-on read and the software mapping.
- id: 01M9GFM4602AT9671WZBQ47TT7
  author: Steve Vine
  at: 2026-12-10T17:22:10.751789Z
  text: |-
    Merged as edb9fb675 (#2502), on staging 10 Dec ~17:05 GMT (deploy + Browser smoke green, run 48598679201). Staging tick, E2E Test Company, as E2E Admin A:
    - The Fake Intune Devices feed now has a follow-on read /deviceManagement/managedDevices/{id}/detectedApps (items value, attach_as apps, on_forbidden skip) and the Installed software mapping (name ← displayName, version ← version, publisher ← publisher). The feed form showed the new records editor; previewed 12/12 mapped, each with its software; approved and run.
    - Discovered ▸ Software, Found in Devices: five titles, each once — Google Chrome 131 on 12 devices, Microsoft 365 Apps on 7, Java 8 Update 381 on 4, 7-Zip 19 and 7-Zip 23 on 2 each. Java's window lists LT-02, 03, 06, 11 at 8.0.3810.9, each linking to the device's window.
    - Polaris inventory_find_devices_with_software "Java 8" gives the same 4 devices and version.
    Screenshots: ~/compass-uat/sajrxtp/COM-2501/.
    For pre-UAT to look at: the title reads "Java 8 Update 381 8" (the roll-up adds the major version to a name that already has it, as server software does).
- id: 01M9GG40VE48C3Q70FA6PJC6RN
  author: Steve Vine
  at: 2026-12-10T17:30:51.629912Z
  text: |-
    Pre-UAT (Claude), 10 Dec ~17:29 GMT, staging edb9fb675, E2E Test Company, E2E Admin A: **Passed**, with one wording fix-forward (COM-2518).
    - Discovered ▸ Software: five device titles, each once: Google Chrome 131 on 12 devices, Microsoft 365 Apps on 7, Java 8 on 4, 7-Zip 19 on 2, 7-Zip 23 on 2, each with its version(s). Found in reads "Devices".
    - A device lists its software: E2E-LT-07's window shows "Installed software (2)", Chrome 131.0.6778.140 and Microsoft 365 Apps 16.0.18227.20162, each with publisher and "Listed by Fake Intune".
    - Titles repeat a version already in the name: "Java 8 Update 381 8", "Microsoft 365 Apps for enterprise - en-gb 16". → COM-2518.
    - Couldn't check: "Installed on N devices" on a register entry and the Security Feed's exposure. No register entry matches a device title yet, and adding one would take a title out of Steve's Discovered list. Steve: on Discovered ▸ Software, add 7-Zip 19 to Inventory and check the entry reads "Installed on 2 devices" listing LT-…; then a 7-Zip CVE in the Security Feed should name those devices.
    - The ~1,200 × 150 run is covered by the integration test, not on staging.
    Screenshots: ~/compass-uat/sajrxtp/COM-2501/.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
ADR 0195 §7. "How many laptops still have Java 8?" Today Compass can't say. Intune's detected apps and Automox's software lists can.

## What people see
- A Devices feed can map each device's **installed software** (name, version, publisher) as a list attached to the device, using the mapping-language task.
- **Discovered ▸ Software** gets each title **once**, with **how many devices** have it and which versions ("Java 8 Update 381 · 37 devices"), never once per laptop. Software discovery rules (ADR 0192) apply to them, as to servers' software.
- A title matched to a Software register entry shows **Installed on N devices** on the entry, with the list. That count feeds the Security Feed's "who is exposed" (ADR 0188) and the entry's support (ADR 0150), as a server's installation does.
- A device's pop-up lists what is installed on it.
- Polaris answers "which devices have X?" and "what's on MP-00055?".

## Done when
- [x] Device software arrives on Discovered ▸ Software once per title, with device counts and versions; rules apply.
- [x] A matched entry shows Installed on N devices; the Security Feed's exposure counts devices.
- [x] A device lists its software.
- [x] A run over ~1,200 devices × ~150 titles stays inside the per-read limits (ADR 0148 §4); test with a large fixture.
- [x] Staging: the test device sources' software appears rolled up in E2E Test Company.

## Notes (implementation)
- Store per-device software in a sighting child table; aggregate to `DiscoveredSoftware`-style rows per company. Reuse ADR 0192 rule matching. Watch the 250,000-item read cap: Intune's org-wide `/deviceManagement/detectedApps` with per-app device reads may be cheaper than per-device; that's configuration, not code.
- **On the chain** (migration + API). Blocked by the fleet checks task (chain order) and needs the mapping-language task.
