---
id: 01MAFPD5QE3PK8DZZZQ623EJGV
created: 2026-12-22T20:17:10.382673Z
updated: 2026-12-22T22:39:13.846428Z
type: task
title: 'A technology asset''s sources show where people look: "Sources and coverage" on its Overview, and a Sources column on the Technology assets list'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2695
sprint: shmmcvn
comments:
- id: 01MAFYH8WERDVGCZ5XT9R8PRCN
  author: Steve Vine
  at: 2026-12-22T22:39:13.294782Z
  text: |-
    Merged in PR #2682 (668139596) on 22 Dec. Not on staging yet.

    What changed:
    - Technology asset page: the "Sources and coverage" card is now at the top of Overview, just under the facts row with Last seen. History still shows the Seen by detail, without the pills.
    - Inventory ▸ Technology assets: there's a new Sources column after Status. It shows a small pill for each source that sees the asset, with the date and what that source provides on hover. A stale source is marked. When nothing checks the asset, the cell shows a dimmed dash ("Nothing checks it"). Sorting the column puts assets with the most detecting sources last when ascending, first when descending. The column is in the column chooser. The pills arrive with the list, so there's no extra wait per row.
    - Devices window: the source pills now sit at the top, above the device details (before, they were further down, under the directory section).
    - The "Discovered by" column is unchanged.

    Merging was held up by two new security advisories in libraries, which made the required dependency check fail on every PR. COM-2698 fixed both, and it's merged.
assignee: steve
label:
- improvement
priority: high
task_status: review
---
Steve, 22 Dec, testing sprint 144 on staging: "nothing really looks any different". COM-2666 put the source pills only at the top of an asset's **History** tab (Seen by has lived there since COM-2378), and the Technology assets list has no column for them. So the sprint's most visible signal, which sources see this machine and whether anything checks it, is hidden.

**Done when**
- **Technology asset Overview:** the "Sources and coverage" card (its pills, plus the coverage line, e.g. "Vulnerabilities: missing updates from Automox; 3 apps inferred" or "nothing checks it") sits near the top of Overview, beside or under the facts row with Last seen. History keeps Seen by's detail (Add a source, Take out of Inventory), without repeating the pills.
- **Technology assets list:** a **Sources** column shows each asset's pills compactly (source name, coloured current / stale / broken; the date on hover), as the Devices list already does. It sits after Status, is sortable by "number of detecting sources", and is in the column chooser. "Nothing checks it" shows as a dimmed dash with that hover.
- **Devices window:** check the pills still sit at the top. No change if they do.
- One fetch for the list; no per-row request.
- Screen conventions (pills never truncate; hit areas) and the standard list rules hold.