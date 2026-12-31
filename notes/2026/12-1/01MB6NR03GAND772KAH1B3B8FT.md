---
id: 01MB6NR03GAND772KAH1B3B8FT
created: 2026-12-31T18:28:08.43295Z
updated: 2026-12-31T19:06:17.760952Z
type: task
title: 'Patching tab: the window of what a patch closes is wide enough to read, without wrapping package names'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2793
sprint: svc4rgm
comments:
- id: 01MB6QXVQWA17NWQTBXNWT5ATA
  author: Steve Vine
  at: 2026-12-31T19:06:17.724341Z
  text: |-
    Pre-UAT on staging f90c4438c, 31 Dec: PASSED. On srv-rig-ubuntu's Patching tab, libxml2's "26 vulnerabilities" window shows nine at once; no value takes more than two lines and Released stays on one. No errors. Screenshot: ~/compass-uat/sprint-147/COM-2793/window.png

    Seen, not fixed: the advisory in brackets after a Linux patch's name can differ between readings when several share a release date (USN-8910-1 one time, UBUNTU-CVE-2026-86138 the next). The package, version and counts don't change.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in the pre-UAT pass of COM-2790 on staging (31 Dec). On an asset's Patching tab, a patch's "26 vulnerabilities" opens a window whose Patch column is so narrow that "libxml2 2.9.14+dfsg-1.3ubuntu3 → libxml2 2.9.14+dfsg-1.3ubuntu3.4 (UBUNTU-CVE-2025-49794)" takes nine lines, and Released takes two.

## Fix
- A wider window, up to the screen's width.
- Released stays on one line; the package's change takes two lines at most at ordinary widths.

## Done when
- On srv-rig-ubuntu in E2E Test Company, libxml2's window shows several vulnerabilities at once, with no value over two lines.

Independent: screen only. Fixed before the release that carries COM-2790.