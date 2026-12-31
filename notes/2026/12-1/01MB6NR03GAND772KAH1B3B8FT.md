---
id: 01MB6NR03GAND772KAH1B3B8FT
created: 2026-12-31T18:28:08.43295Z
updated: 2026-12-31T18:30:34.125567Z
type: task
title: 'Patching tab: the window of what a patch closes is wide enough to read, without wrapping package names'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2793
sprint: svc4rgm
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found in the pre-UAT pass of COM-2790 on staging (31 Dec). On an asset's Patching tab, a patch's "26 vulnerabilities" opens a window whose Patch column is so narrow that "libxml2 2.9.14+dfsg-1.3ubuntu3 → libxml2 2.9.14+dfsg-1.3ubuntu3.4 (UBUNTU-CVE-2025-49794)" takes nine lines, and Released takes two.

## Fix
- A wider window, up to the screen's width.
- Released stays on one line; the package's change takes two lines at most at ordinary widths.

## Done when
- On srv-rig-ubuntu in E2E Test Company, libxml2's window shows several vulnerabilities at once, with no value over two lines.

Independent: screen only. Fixed before the release that carries COM-2790.