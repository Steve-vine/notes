---
id: 01MB8EGDBZ6TDV2GYNYZ0RM2J5
created: 2027-01-01T11:00:08.703114Z
updated: 2027-01-01T20:04:10.875351Z
type: task
title: 'Inventory ▸ Devices: a Status column (Live, Missing, Gone), and the "Device" column is called Name'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2804
sprint: svc4rgm
comments:
- id: 01MB930B854HSY5ZJT74SJD9YN
  author: Steve Vine
  at: 2027-01-01T16:58:22.341415Z
  text: |-
    Built and merged (PR #2791).

    Inventory ▸ Devices has a Status column and filter: Live, Missing or Gone. The "Device" column is now headed "Name". Polaris can filter by the same status.

    Checked: 69 backend and 168 screen tests pass.
- id: 01MB9DMJFVXY3345ATHP5P8F62
  author: Steve Vine
  at: 2027-01-01T20:04:10.875183Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. Status filters to 35 Live and 1 Missing, 36 in all; the first column is called Name. None is Gone on staging.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "Rename 'Device' column to Name on Devices" and "Add a Status column to devices". Then, on the suggested statuses: "For Device status change 'Not seen lately' to 'Missing'."

## Today
The first column after Ref is headed "Device"; the other tabs say Name. Devices has no Status. Nobody sets one: what Compass knows is when a source last saw each device, and whether every source has dropped it.

## Fix
1. **Device → Name**, in the heading and the Columns picker. Its id stays, so saved choices and sorts hold.
2. **Status**, drawn as the same coloured dot as on the other tabs, straight after Kind. Worked out, never typed:
   - **Live:** a source has seen it within the days Inventory ▸ Settings allows (14 on production).
   - **Missing:** still in a source, but not seen within those days, or no source says when.
   - **Gone:** gone from every source. Those are hidden unless the "Gone" filter asks, as now.
   Hover says when it was last seen and by which source.
   (A disabled Entra ID account stays in the Enabled column.)
3. Sortable and shown by default. A Status filter for Live and Missing; the Gone filter stays as it is.
4. It uses the same days and the same rule as the ageing of a device's other answers, in one place, so a device isn't Live with an aged answer from its newest source.
5. Shown in the device's window too, and given by Polaris's device list.

**This only labels devices.** Nothing is left out of any figure: Steve has said stale devices are removed at their source, not hidden in Compass.

## Done when
- Changing the days in Settings moves devices between Live and Missing.
- Each filter's count equals its rows.
- A device seen by one current source and one stale one is Live.

On the chain: an API change, no migration. Same list as COM-2800 and COM-2801; build them together. Not started: waiting for Steve.