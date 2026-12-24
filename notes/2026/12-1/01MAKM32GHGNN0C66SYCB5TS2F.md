---
id: 01MAKM32GHGNN0C66SYCB5TS2F
created: 2026-12-24T08:53:39.985826Z
updated: 2026-12-24T09:13:23.727867Z
type: task
title: A server's Software tab badge reads "3874 advisories" with no thousands separator, while the list it opens says 3,874
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2709
sprint: shmmcvn
comments:
- id: 01MAKN76GFHZ8ED7X3X30PWTQ5
  author: Steve Vine
  at: 2026-12-24T09:13:23.727715Z
  text: |-
    Merged to main (PR #2696, 49b253c6e). It is not on staging yet.

    What changes:
    - The badge on a server's Software tab now matches the Advisories tab it opens: "3,874 advisories, 84 known exploited". One reads "1 advisory".
    - On the same tab, a row's instance count ("3 instances") and its licence count are formatted the same way.
    - On a Software register entry, the Licences figure ("1,200 used of 1,500") and the Over-allocated pill are formatted too.
    - Every count beside a tab name, and beside a section that folds, now uses a thousands separator. That covers a device's Installed software section and a Software entry's Devices tab, which read 1,142 instead of 1142.

    I checked the counts on the Software entry's Advisories tab (the views, results, page bar, "N advisories say…" and where each advisory stands) and the window that lists its assets. They were already formatted.

    To check on staging: open E2E pre-UAT 102 dc-1 ▸ Software. Windows Server 2019's badge should read "3,874 advisories, 84 known exploited".
assignee: steve
label:
- bug
priority: low
task_status: review
---
Found in the pre-UAT check of COM-2707 on 23 Dec (staging db7667ceb).

On E2E Test Company's server E2E pre-UAT 102 dc-1, under Software, Windows Server 2019's badge reads "3874 advisories, 84 known exploited". The Advisories tab it opens reads "Not patched 3,874".

**Done when**
- Every count in the technology asset's Software tab badges is formatted like the rest of Compass ("3,874 advisories"), and singular and plural stay right.
- Look for other bare large counts on the same tab, and on the device and Software register screens touched by COM-2706 and COM-2707, and format them the same way.
- A Vitest test.