---
id: 01MA6QM3KYEH9ZMQ7WFR2QK9F6
created: 2026-12-19T08:45:16.28633Z
updated: 2026-12-19T08:59:01.904114Z
type: task
title: 'Overview ▸ Change log: every release by version and date, opening to one line per new feature, improvement or fix'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2633
sprint: sjwgmjf
blocked_by:
- 01MA6QKR6H8SVDDE2N3YQSANSX
assignee: steve
label:
- feature
priority: medium
task_status: active
---
Sprint 143 (Change log). Follows ADR 0201 (COM-2631) and the line format from COM-2632.

## Why
People need one place to see what changed in Compass and when.

## What people see
- **Change log** in the Overview group of the Compass menu, open to every internal person (portal accounts don't see it). The version number at the foot of the Compass menu opens it too.
- A standard list: each release on one row with its **version** and **date**, newest first. The release this Compass is running is marked.
- Opening a row shows one line per change, each with a **New**, **Improved** or **Fixed** pill. Several can be open at once, and the newest release starts open.
- A search box and a New / Improved / Fixed filter narrow the lines across every release. A release with no matching lines is hidden while filtering. The filter is kept in the address, like other lists.
- On staging, each staging build is listed as its own release, named after its build.

## Done when
- [ ] The page is in Overview and opens for an internal person without an Admin permission. A portal account can't reach it.
- [ ] Releases are newest first with version and date, and each opens to its lines with the right pill.
- [ ] The running release is marked. The menu-foot version links to the page.
- [ ] Search and the kind filter work across releases, and the address keeps them.
- [ ] It follows the screen conventions (page header, ListTable, pills that never truncate), and the screen-conventions test passes.
- [ ] Browser smoke covers the page.

## Notes
- **On the chain** (new API: the change log, read by any internal person).
- ListTable has no expanding rows yet (inventory/AccessCard.tsx does one by hand). Add the expanding row to the kit rather than copy it.