---
id: 01MAKM32GHGNN0C66SYCB5TS2F
created: 2026-12-24T08:53:39.985826Z
updated: 2026-12-24T08:56:11.373057Z
type: task
title: A server's Software tab badge reads "3874 advisories" with no thousands separator, while the list it opens says 3,874
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2709
sprint: shmmcvn
assignee: steve
label:
- bug
priority: low
task_status: active
---
Found in the pre-UAT check of COM-2707 on 23 Dec (staging db7667ceb).

On E2E Test Company's server E2E pre-UAT 102 dc-1, under Software, Windows Server 2019's badge reads "3874 advisories, 84 known exploited". The Advisories tab it opens reads "Not patched 3,874".

**Done when**
- Every count in the technology asset's Software tab badges is formatted like the rest of Compass ("3,874 advisories"), and singular and plural stay right.
- Look for other bare large counts on the same tab, and on the device and Software register screens touched by COM-2706 and COM-2707, and format them the same way.
- A Vitest test.