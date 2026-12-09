---
id: 01M9EF16RJN4NJZ6FHV49FJKT3
created: 2026-12-09T22:33:21.938132Z
updated: 2026-12-09T22:35:02.758923Z
type: task
title: 'A new Collection feed area, Devices: any integration can feed device sightings into Inventory ▸ Devices with fixed coverage answers (managed, compliant, encrypted, protected, patches, last seen)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2497
sprint: sajrxtp
blocked_by:
- 01M9EF0T05S4X8VRW5RTZMG29K
assignee: steve
label:
- feature
priority: medium
task_status: todo
---
ADR 0195 §4. Today a feed into Inventory puts each item on **Discovered** for a person to decide one by one. That's wrong for about 1,200 laptops, and it has nowhere to put "is it encrypted?". So a fifth area joins Vulnerabilities, Inventory and the two Secrets areas.

## What people see
- Setting up a feed on any Collection integration offers **Devices** as an area. Its slots:
  - **Required:** the service's ID for the device, Name.
  - **Who it is:** Serial number, Entra ID device ID, Make, Model, Operating system, OS version, Primary user, IP addresses, Ownership (company or personal), First seen, Last seen.
  - **Coverage answers:** Managed, Compliant, Encrypted, Protected (EDR installed and active), Active threats, Missing patches, Critical or high missing, Oldest missing patch, Needs restart, Agent version.
  - Up to ten named facts, and Status (present or gone).
- The rest is as for every feed (ADR 0147). A feed is born waiting for approval. Approving or changing it needs *Administer the inventory*. Preview saves nothing. A run that would add or mark gone far more than usual is held for a person. Closing is by what the source says, or by missing from a complete read (gone).
- Each device a feed brings in is a **sighting**, shown on Inventory ▸ Devices with its source ("SentinelOne · Endpoints"). Until the joining task, a sighting not yet tied to an Entra ID device is its own row, marked with its source.
- A device's pop-up shows each source's answers and when that source last saw it.
- Polaris can propose and preview a Devices feed. Approval stays on screen.

## Done when
- [ ] Devices is an area on the feed screen with the slots above. Polaris knows its shape.
- [ ] Approve, preview, held runs, closing and gone work as in the other areas, with tests.
- [ ] Sightings show on the Devices tab and in the device's pop-up, per source.
- [ ] The no-service-code test (COM-1696) still passes: nothing names a service.
- [ ] On staging, a feed from the test device sources (staging test task) brings devices into E2E Test Company.

## Notes (implementation)
- `models/collection_feed.py:27-31` add `FeedArea.devices`; slot shape in `core/feeds/areas.py` (as 193-237 for inventory), approval right `inventory.admin`; applier `core/feeds/devices.py` registered like `core/feeds/inventory.py`; typed columns for the coverage answers (not JSONB facts) so checks can query them.
- New `device_sightings` table (company, feed source, native id, typed slots, last_seen from the service, gone_at). The Devices tab API returns Entra devices + unjoined sightings.
- **On the chain** (migration + API). Blocked by the Devices-moves-to-Inventory task.
