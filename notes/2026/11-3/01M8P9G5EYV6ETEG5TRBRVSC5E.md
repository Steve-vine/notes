---
id: 01M8P9G5EYV6ETEG5TRBRVSC5E
created: 2026-11-30T13:14:54.302197Z
updated: 2026-11-30T13:23:06.804053Z
type: task
title: 'In Vulnerabilities grouped by issue, a vulnerability opens with one click: each server''s line opens it, and a group on one server opens straight away'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2313
sprint: srsrrbg
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent** (screen only; no migration or API change). Steve found it on 30 Nov while testing sprint 133.

## What's wrong
On Vulnerabilities ▸ Register with **Group by issue** on, clicking a group only expands or collapses it. Inside, each server's line has:
- the **server name**, which opens the server's technology asset, not the vulnerability;
- a small **VUL-n** reference, which is the only way to open the vulnerability.

Steve couldn't find a way to open one. Landing on the asset from what looks like the vulnerability's line is surprising.

## What people see after the fix
- **A server's line opens its vulnerability:** clicking anywhere on an expanded group's server line opens that server's vulnerability, as a row in the ungrouped list does. The line shows the reference, server, state, owner and fix-by date, and reads as a link (pointer, hover, "Open VUL-81 ›" at its end).
- **The asset is a separate link:** a small asset link at the end of the line ("AST-71 ›"). It no longer sits under the server's name.
- **A group on one server opens straight away:** clicking it opens that vulnerability. The caret still expands it for anyone who wants the line.
- **Groups on several servers** still expand and collapse on click, as now. The group's own selection box (for bulk actions) and the bulk actions are unchanged.
- **Keyboard:** a line can be opened with Enter, and the group's toggle stays a button with its expanded state announced.

## Notes (technical)
- `app/frontend/src/vulnerabilities/RegisterTab.tsx`: the group row (`onToggle`) and `IssueSystems` (the per-vulnerability `Group` with the `containerPath` and `vulnerabilityPath` anchors). Use the same `LinkRow` behaviour as the ungrouped list. Keep `e.stopPropagation()` on the selection box.
- Update the register tests for the grouped view and `screen-conventions.test.ts`. Check the Browser smoke's Vulnerabilities walk still passes.

**Done when:**
- In CI, clicking a server's line in an expanded group opens that vulnerability; a one-server group opens its vulnerability on click; a several-server group expands.
- On staging, grouped by issue, the CHB-17 group opens VUL-n for mpwxautomate from its line, and a one-server group opens directly.