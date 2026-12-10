---
id: 01M9EF2HPSDQTYB426R3PHHAQC
created: 2026-12-09T22:34:05.913645Z
updated: 2026-12-10T14:06:05.627814Z
type: task
title: 'Software found on devices rolls up into the Software register: once per title with a device count and versions, never once per laptop, feeding the Security Feed and support'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2501
sprint: sajrxtp
blocked_by:
- 01M9EF27M85P066DG10G7C7ZXN
assignee: steve
label:
- feature
priority: medium
task_status: active
---
ADR 0195 §7. "How many laptops still have Java 8?" Today Compass can't say. Intune's detected apps and Automox's software lists can.

## What people see
- A Devices feed can map each device's **installed software** (name, version, publisher) as a list attached to the device, using the mapping-language task.
- **Discovered ▸ Software** gets each title **once**, with **how many devices** have it and which versions ("Java 8 Update 381 · 37 devices"), never once per laptop. Software discovery rules (ADR 0192) apply to them, as to servers' software.
- A title matched to a Software register entry shows **Installed on N devices** on the entry, with the list. That count feeds the Security Feed's "who is exposed" (ADR 0188) and the entry's support (ADR 0150), as a server's installation does.
- A device's pop-up lists what is installed on it.
- Polaris answers "which devices have X?" and "what's on MP-00055?".

## Done when
- [ ] Device software arrives on Discovered ▸ Software once per title, with device counts and versions; rules apply.
- [ ] A matched entry shows Installed on N devices; the Security Feed's exposure counts devices.
- [ ] A device lists its software.
- [ ] A run over ~1,200 devices × ~150 titles stays inside the per-read limits (ADR 0148 §4); test with a large fixture.
- [ ] Staging: the test device sources' software appears rolled up in E2E Test Company.

## Notes (implementation)
- Store per-device software in a sighting child table; aggregate to `DiscoveredSoftware`-style rows per company. Reuse ADR 0192 rule matching. Watch the 250,000-item read cap: Intune's org-wide `/deviceManagement/detectedApps` with per-app device reads may be cheaper than per-device; that's configuration, not code.
- **On the chain** (migration + API). Blocked by the fleet checks task (chain order) and needs the mapping-language task.
