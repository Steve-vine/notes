---
id: 01M8P9G5EYV6ETEG5TRBRVSC5E
created: 2026-11-30T13:14:54.302197Z
updated: 2026-11-30T15:58:09.017441Z
type: task
title: 'In Vulnerabilities grouped by issue, a vulnerability opens with one click: each server''s line opens it, and a group on one server opens straight away'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2313
sprint: srsrrbg
comments:
- id: 01M8PC3YZBRM2GD2RXX4A1SWCR
  author: Steve Vine
  at: 2026-11-30T14:00:40.171473Z
  text: |-
    Built: PR #2317, merged to main (goes to staging with the sprint's deploy).

    What people see, on Vulnerabilities ▸ Register with Group by issue on:
    - Each server's line in an opened issue now opens that server's vulnerability, from anywhere on the line, the way a row of the ungrouped list does. The line shows the reference, the server, state, owner, fix-by date, and "Open VUL-n ›" at its end, with a pointer and a hover shade. The reference is a real link, so you can Tab to it and press Enter.
    - The server's name no longer opens the asset. Instead there's a small "Asset ›" link at the end of the line.
    - An issue on one server opens its vulnerability as soon as you click its row. It reads "Open VUL-n ›" under its title. The caret still opens the line in place, and its selection box only selects it.
    - Issues on several servers still open and close in place on click. The selection boxes and bulk actions are unchanged.

    What differed: the asset link reads "Asset ›", not "AST-71 ›". The register doesn't carry the asset's reference, and adding it would have meant an API change. It goes to the right asset.

    Steve to check on staging: grouped by issue, open the CHB-17 group and click mpwxautomate's line. It should open that VUL-n, and "Asset ›" should open the server. Then click a group on one server and it should open its vulnerability directly.
- id: 01M8PJV2KSG0N9NX3RH3HW3YBY
  author: Steve Vine
  at: 2026-11-30T15:58:09.017257Z
  text: |-
    **Pre-UAT: Failed (in part)**, fixed forward as COM-2322 (staging 10369550b, 30 Nov ~15:56, E2E Admin A, E2E Test Company)

    **Steps:** Vulnerabilities ▸ Register with Group by issue on.

    **Seen:**
    - **Server lines work:** expanding "Administrators include accounts not on the allowed list (CHB-17)" (2 systems) shows a line per server. Each line ends in "Open VUL-n ›" and a small "Asset ›". Clicking srv-rig-ubuntu's line opened **VUL-85**, and "Asset ›" points at the server's asset.
    - **One-vulnerability issue, the row works:** for "E2E UAT4 Polaris company-wide - no MFA on the VPN", the row shows "Open VUL-17 ›", and clicking its Severity cell opened **VUL-17**.
    - **Failed, the title:** clicking that issue's **title** only expanded it, as before. The title is the expand button, so the part people actually click still doesn't open the vulnerability.
    - **Several-server issues** still expand on click, as intended.

    **Fix forward:** COM-2322. A one-vulnerability issue's title becomes a link to it, and a separate caret expands it.

    **Differs from the task:** the asset link reads "Asset ›", not "AST-71 ›". The Register doesn't carry the asset's reference, and adding it would be an API change.
assignee: steve
label:
- improvement
priority: medium
task_status: review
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