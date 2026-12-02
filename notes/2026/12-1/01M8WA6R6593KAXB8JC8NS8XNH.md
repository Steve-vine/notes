---
id: 01M8WA6R6593KAXB8JC8NS8XNH
created: 2026-12-02T21:22:40.965748Z
updated: 2026-12-02T23:05:07.052448Z
type: task
title: 'Asset page layout (3 of 7): Technology asset — Software tab: everything installed, register entries and discovered alike, with filter chips by support and a search'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2381
sprint: s5b5ggc
blocked_by:
- 01M8WA52TXZWFE84E4WST7ZMAW
- 01M8W3F9FMZN6H91Q8HGTJAGKA
comments:
- id: 01M8WG294YVP2ZSYDH4DWVKYPS
  author: Steve Vine
  at: 2026-12-02T23:05:05.950628Z
  text: |-
    Merged: PR #2381 (0b56255ea), 2 Dec 23:04. Screen only, no migration, no API change.

    What people now see on a technology asset
    - A Software tab between Overview and History, its count the number of rows; the Installed software card is no longer on Overview.
    - Chips with counts: All, Out of support (danger dot), Supported, Support not recorded, Not in Software register; and a Filter software… search. Chip and search are kept in the address (?software=…, ?softwareq=…), so a reload keeps them; counts are of what the search leaves.
    - Table: Ref / Software · version / Publisher / Support / Licences, out of support first.
    - Software discovery found on the asset but not yet in the register is listed too: no ref, a Discovered badge, "Not in the Software register", support from the dates discovery knows, and a link to Discovered ▸ Software for this asset, already searched to it (replaces the old "N found by discovery…" link).
    - Add software, Edit count, Remove and Record licences as before; on a decommissioned asset only Remove, with a reason.
    - Nothing installed: tab hidden, except editors see it empty with Add software.
    - The "out of support" Needs attention row and the Software support line in Security health now open this tab.
    - The owner portal's Installed software card is unchanged.

    For Steve to check
    - Chips filter by the support pill a row shows, so an unregistered row can count under both "Out of support" and "Not in Software register" (chips don't add up to All).
    - The tab's out-of-support count can be higher than Needs attention / Security health, which count register entries only (what feeds the asset's support). If you'd rather the chips count register entries only, it's a small change.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Stacked on task 2 (COM-2375).** Screen only. **Needs COM-2367** (discovered software counts as installed on the asset, and in its support) for the counts and support to be right. Design: https://claude.ai/artifact/YJuP5eQ7Guu7EtjqGoHr3m, Software tab.

## What Steve wants
Today's **Installed software** card becomes the Software tab:
- **Filter chips** across the top, each with its count:
  - All
  - Out of support (in the danger colour)
  - Supported
  - Support not recorded
  - Not in Software register (found by discovery, not yet sorted)
- A **Filter software…** search and **Add software** (permissions as today). The chips and search are URL-backed like the other list filters.
- **Table:** Ref / Software · version / Publisher / Support (pill) / Licences.
  - Discovered rows have no ref and show a "Discovered" badge. They link to Discovered ▸ Software to sort them, replacing today's "N found by discovery and not in the Software register" link.
  - Sorted with out of support first.
- Edit and remove a row as today. When the asset is decommissioned, only remove is allowed, with a reason, as today.
- The tab's count is the number of rows.
- The empty state is the tab being hidden (COM-2374's rule), except for editors, who see it with Add software.

## Done when
- In E2E Test Company, an agent-reported server's Software tab lists its register and discovered software, with the right chip counts.
- Each chip filters, and the filter survives a reload.
- Add, edit and remove work as before.