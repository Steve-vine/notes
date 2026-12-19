---
id: 01MA6QM3KYEH9ZMQ7WFR2QK9F6
created: 2026-12-19T08:45:16.28633Z
updated: 2026-12-19T09:47:42.825329Z
type: task
title: 'Overview ▸ Change log: every release by version and date, opening to one line per new feature, improvement or fix'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2633
sprint: sjwgmjf
blocked_by:
- 01MA6QKR6H8SVDDE2N3YQSANSX
comments:
- id: 01MA6V6EB9095ZXDKEB48PJPH8
  author: Steve Vine
  at: 2026-12-19T09:47:42.825143Z
  text: |-
    Done: merged in PR #2626 (ea129a7d8), 19 Dec.
    - Overview ▸ Change log sits after Library. Every internal person can open it, with no permission needed. Portal accounts are refused, by the API too.
    - Releases are listed newest first, with version, date and a summary ("12 changes · 3 new, 5 improved, 4 fixed"). Each row opens beneath itself to its lines with New, Improved and Fixed pills. Several can be open at once, and the newest starts open.
    - The running release is marked "This Compass". On staging it is the build, named after its staging tag.
    - Search and the Kind filter work across every release and are kept in the address. While filtering, only releases with matching lines show, each one open.
    - The version at the foot of the Compass menu opens the page.
    - The opening row is a new piece of the shared list kit, ready for other lists.
    - The screen-conventions tests pass, and the browser smoke's every-screen walk includes the page. The viewer's menu has to offer Change log.
assignee: steve
label:
- feature
priority: medium
task_status: review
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