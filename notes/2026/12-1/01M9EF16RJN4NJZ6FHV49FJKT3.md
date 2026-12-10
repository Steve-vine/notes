---
id: 01M9EF16RJN4NJZ6FHV49FJKT3
created: 2026-12-09T22:33:21.938132Z
updated: 2026-12-10T14:20:01.725739Z
type: task
title: 'A new Collection feed area, Devices: any integration can feed device sightings into Inventory ▸ Devices with fixed coverage answers (managed, compliant, encrypted, protected, patches, last seen)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2497
sprint: sajrxtp
blocked_by:
- 01M9EF0T05S4X8VRW5RTZMG29K
comments:
- id: 01M9EHHXMZW0Y37XGKPQKVWTDV
  author: Steve Vine
  at: 2026-12-09T23:17:26.815639Z
  text: |-
    Started 9 Dec ~23:30 GMT, ahead of COM-2496 (which waits for COM-2494, ETA ~06:30–07:00 GMT 10 Dec). Built so far, on branch feature/com-2497-devices-feed-area (commit 38b44ffac, no PR yet):
    - Devices is a feed area with every slot listed above, approved under "Administer the inventory". Polaris's feed tools name it.
    - Each device a feed brings in is kept as a sighting carrying its source's answers. An answer the feed doesn't map reads "doesn't say", never "no".
    - A sighting is gone when its Status says so or a complete read no longer has it. It is kept, and comes back if the device reappears. Two feeds never mark each other's devices gone.
    - Tests: preview, run, failed read, gone and back, two feeds, Status. The unit suite passes, including the no-service-code test.
    Still to do: showing sightings on the Devices tab and in the pop-up (needs 2496's tab), then the PR stacked on 2496 and the staging run against the fake device sources (COM-2502).
- id: 01M9G56K9XW399ZANJAM6KD3YC
  author: Steve Vine
  at: 2026-12-10T14:20:01.725509Z
  text: |-
    Pre-UAT, 10 Dec 14:14–14:18 GMT, staging 9e400f309, E2E Test Company — **Passed** (one wording fix in COM-2509).

    What I checked:
    - **The feed screen.** "Devices" is offered under Into. Fake SentinelOne's Devices feed is Live, approved by E2E Admin A at 13:33, runs every six hours and closes when a complete read no longer has a device.
    - **Preview** read 11 and mapped 11, saving nothing ("11 already open, 11 updated").
    - **Run now** gave "11 updated" with no duplicates.
    - **On the tab**, each laptop shows its sources.
    - **The pop-up** shows each source's own answers, with "Doesn't say" where a source is silent, never "No". It also shows when each source was read and its last-seen date (E2E-LT-03).

    Not seen on screen:
    - No gone device exists in the fixture, so gone and held runs are only covered by tests.
    - My Polaris connection predates this deploy, so I couldn't ask it about the area's shape.

    Defect: the Feeds tab intro still says "into Vulnerabilities, Inventory or Secrets". It's in COM-2509.

    Screenshots: ~/compass-uat/sajrxtp/COM-2497/.
assignee: steve
label:
- feature
priority: medium
task_status: review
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
- [x] Devices is an area on the feed screen with the slots above. Polaris knows its shape.
- [x] Approve, preview, held runs, closing and gone work as in the other areas, with tests.
- [x] Sightings show on the Devices tab and in the device's pop-up, per source.
- [x] The no-service-code test (COM-1696) still passes: nothing names a service.
- [x] On staging, a feed from the test device sources (staging test task) brings devices into E2E Test Company.

## Notes (implementation)
- `models/collection_feed.py:27-31` add `FeedArea.devices`; slot shape in `core/feeds/areas.py` (as 193-237 for inventory), approval right `inventory.admin`; applier `core/feeds/devices.py` registered like `core/feeds/inventory.py`; typed columns for the coverage answers (not JSONB facts) so checks can query them.
- New `device_sightings` table (company, feed source, native id, typed slots, last_seen from the service, gone_at). The Devices tab API returns Entra devices + unjoined sightings.
- **On the chain** (migration + API). Blocked by the Devices-moves-to-Inventory task.
