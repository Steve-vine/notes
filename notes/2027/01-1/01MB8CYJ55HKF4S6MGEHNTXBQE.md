---
id: 01MB8CYJ55HKF4S6MGEHNTXBQE
created: 2027-01-01T10:32:55.205631Z
updated: 2027-01-01T20:04:08.37664Z
type: task
title: 'Inventory ▸ Code and images and Devices: the Sources column looks like Technology assets'''
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2801
sprint: svc4rgm
comments:
- id: 01MB92QXZQB15MCB5HSS76YYN5
  author: Steve Vine
  at: 2027-01-01T16:53:46.614994Z
  text: |-
    Built and merged (PR #2790).

    Devices and Code and images now show their Sources the way Technology assets do: a pill for each source, and one that no longer has the item dimmed with "No longer there".

    Checked: 15 backend and 160 screen tests pass.
- id: 01MB9DMG1RCYSWX6AP85DPWESZ
  author: Steve Vine
  at: 2027-01-01T20:04:08.376449Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed on Devices: one pill for each integration, coloured by how current it is. Couldn''t check: Code and images (the test company has none) and the dimmed pill for a source that dropped the device; both are covered by automated tests.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "Change the Code and images and Devices soures columns to look like technology assets."

## Today
- **Technology assets (the one to match, COM-2788):** one pill per integration, its main name only ("Automox"), coloured by its worst feed: teal current, yellow stale, red broken. Hover gives each feed's full name, what it provides, when it last saw the asset and its state.
- **Code and images:** the same pills, but each also has a date ("Aikido · 31 Dec 2026").
- **Devices:** its own pills: grey, in capitals, one per source record (so one integration can show twice), no state. Hover gives the full name and last seen only.

## Fix
1. **Code and images:** drop the date from the pill; it is already on hover. Nothing else uses `dated` on `SourcePillsCell`, so remove it.
2. **Devices:** use the same pills (`SourcePillsCell`), with the same names, colours, grouping and hover. Each device's state and what each source provides come from the same coverage rules its own window and the "Stale source" filter use, so all three agree.
3. **A source a device has gone from** still shows, dimmed, saying "No longer there" on hover. Technology assets has no such case, so this stays Devices' own. Where an integration has both a live and a gone record, the live one decides the pill.
4. Clicking a device's sources still opens the device. Its Sources column still isn't sortable. Filters are unchanged.
5. Code and images narrows its column to suit.

## Done when
- The same integration's pill looks the same on all three tabs: name, case, colour, size and hover.
- A device seen by two feeds of one integration shows one pill, with both on hover.
- A device the "Stale source" filter finds has a yellow or red pill.
- Devices opens as quickly as now: its list reads every device at once (about 1,800 on production).

On the chain if Devices' list needs each source's state added to the API; no migration. Goes well with COM-2800 (same list). Not started: waiting for Steve.