---
id: 01MAFPD5QE3PK8DZZZQ623EJGV
created: 2026-12-22T20:17:10.382673Z
updated: 2026-12-23T09:35:40.796604Z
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
- id: 01MAH4397WQC6HFWGT17XSVNH5
  author: Steve Vine
  at: 2026-12-23T09:35:40.796284Z
  text: |-
    Pre-UAT check, 23 Dec, staging 0b0f84ec6, signed in as E2E Admin A in E2E Test Company: **Passed**

    1. Technology asset Overview (AST-95, E2E-LT-03): "Sources and coverage" sits straight under the facts row, under the Last seen card (22 Dec 2026, Fake Automox). It shows four pills, each with its date: Endpoint baseline, Fake Automox, Fake Intune, Fake SentinelOne. Under them: "Vulnerabilities: missing updates from Fake Automox (staging test, COM-2502) · Devices; 3 apps inferred". An asset nothing reports (AST-76) reads "No source sees it." and "Vulnerabilities: nothing checks it".
    2. History: AST-95's History shows Seen by with "Add a source" and "Seen through its device DEV-990…", with no pills. srv-rig-ubuntu's History shows Seen by with the server agent's line and "Take out of Inventory", also with no pills.
    3. Technology assets list: there's a Sources column straight after Status.
       - Each source is a pill. Current ones are green, stale ones amber (Nessus on AST-79 and others). No pill is cut off.
       - Hovering Fake Intune on AST-95 shows: "Fake Intune (staging test, COM-2502) · Devices / Provides inventory, installed software, settings / Last saw it 22 Dec 2026 / Current".
       - Assets with no source show a grey dash. Hovering it shows "Nothing checks it: no source sees it".
    4. Sorting: the heading sorts both ways. Descending puts srv-rig-rocky (3) and srv-rig-ubuntu (2) first, then the one-source assets; ascending puts the "Nothing checks it" rows first. The order follows how many sources detect, not how many pills there are. So E2E-LT-03, with four pills, sorts with the one-source rows, and the two "Known exploited"-only assets sort with the dashes. That matches the spec ("number of detecting sources"), but someone looking at the pills may find it surprising.
    5. Sources is in the column chooser (Columns ▸ Standard), between Status and Criticality.
    6. Each load of the list, and each re-sort, made a single list request, with no request per row.
    7. Devices window (E2E-LT-03): the three source pills, with dates, and the coverage line sit at the top, above Device details. The asset shows a fourth pill, Endpoint baseline, which the device window doesn't. I took that as expected, because the baseline belongs to the asset.

    Not a defect, just something to know: on E2E-LT-03, the long staging names ("Fake Intune (staging test, COM-2502) · Devices") make the Sources column very wide. Real source names will be shorter.

    Screenshots: ~/compass-uat/sprint-144/COM-2695/ (01–07).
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