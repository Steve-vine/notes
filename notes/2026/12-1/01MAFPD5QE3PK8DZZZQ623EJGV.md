---
id: 01MAFPD5QE3PK8DZZZQ623EJGV
created: 2026-12-22T20:17:10.382673Z
updated: 2026-12-22T20:19:16.773247Z
type: task
title: 'A technology asset''s sources show where people look: "Sources and coverage" on its Overview, and a Sources column on the Technology assets list'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2695
sprint: shmmcvn
assignee: steve
label:
- improvement
priority: high
task_status: active
---
Steve, 22 Dec, testing sprint 144 on staging: "nothing really looks any different". COM-2666 put the source pills only at the top of an asset's **History** tab (Seen by has lived there since COM-2378), and the Technology assets list has no column for them. So the sprint's most visible signal, which sources see this machine and whether anything checks it, is hidden.

**Done when**
- **Technology asset Overview:** the "Sources and coverage" card (its pills, plus the coverage line, e.g. "Vulnerabilities: missing updates from Automox; 3 apps inferred" or "nothing checks it") sits near the top of Overview, beside or under the facts row with Last seen. History keeps Seen by's detail (Add a source, Take out of Inventory), without repeating the pills.
- **Technology assets list:** a **Sources** column shows each asset's pills compactly (source name, coloured current / stale / broken; the date on hover), as the Devices list already does. It sits after Status, is sortable by "number of detecting sources", and is in the column chooser. "Nothing checks it" shows as a dimmed dash with that hover.
- **Devices window:** check the pills still sit at the top. No change if they do.
- One fetch for the list; no per-row request.
- Screen conventions (pills never truncate; hit areas) and the standard list rules hold.