---
id: 01MAKM32GHGNN0C66SYCB5TS2F
created: 2026-12-24T08:53:39.985826Z
updated: 2026-12-24T10:19:54.627684Z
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
- id: 01MAKS0ZW38KWQTB0KAK8B070Y
  author: Steve Vine
  at: 2026-12-24T10:19:54.627523Z
  text: |-
    Pre-UAT check, 24 Dec, staging 437c622c6 (Browser smoke green), as E2E Admin A in E2E Test Company. Result: PASSED, except for two things there was no data to check (below). Nothing was saved.

    1. The badge: PASSED
    - E2E pre-UAT 102 dc-1 (AST-33) ▸ Software: Windows Server 2019 Standard's badge reads "3,874 advisories, 84 known exploited". SQL Server 2016's reads "15 advisories, 2 known exploited".
    - The badge opens SFT-17 ▸ Advisories, which reads "Not patched 3,874", "3,874 advisories" and "1–50 of 3,874 advisories". With "Known exploited only" switched on it reads "84 of 3,874 advisories match", so both figures agree. I switched it off again.
    - A badge with nothing known exploited reads the same way. On mpwxautomate.moneypenny.local ▸ Software, .NET 8 reads "13 advisories" and .NET 10 reads "8 advisories".
    - "1 advisory": COULDN'T CHECK on staging. No technology asset in E2E Test Company has a piece of software with exactly one advisory. I read the advisory figures behind every asset that has software: they are 3,874, 15, 57, 64, 13 and 8. The PR's Vitest test does check that a single advisory reads "1 advisory".

    2. Thousands separators on licences, tab counts and folding sections: PASSED where the data allowed
    - No Software entry or device in E2E Test Company has more than 999 licences, devices or installed programs. So I couldn't see 1,142 on a Software entry's Devices tab or a device's Installed software section here. The test covers both.
    - Where a count was over 999, it was formatted. Inventory ▸ Security Feed: the Feed tab's count reads "4,052". Its list reads "4,062 items, 4,052 unread".
    - Small counts are unchanged and still look right:
      - Windows 11 Enterprise 23H2 (SFT-55) shows tabs "Devices 4" and "Deployed on 1", and the list reads "1–4 of 4 devices".
      - E2E-LT-01's window shows Installed software 3, Missing patches 0 and Sources 3.
      - COM-2380 pre-UAT licensed app (SFT-53) shows Licences "2 used of 1" and the pill "Over-allocated 2 of 1".
      - Windows Server 2019 Standard shows Licences "1 used".

    3. Spot check: PASSED
    dc-1's Software tab, the Software entries' Overview, Advisories and Devices tabs, mpwxautomate's tabs and the device window all loaded and looked right. Nothing was broken. The other tab counts (Software 45, Vulnerabilities 659, Configuration 5, Patching 654) read as before.

    Observation, not a defect: the Security Feed tab has a hidden label for screen readers that reads "4052 unread", with no separator. It isn't visible on screen, and it is outside this task's screens.

    For Steve: to see "1 advisory" and a count over 999 live, look at production, or at a company with a large device fleet.

    Screenshots: ~/compass-uat/sprint-144/COM-2709/ (01-dc-1-software-badge, 02-ws2019-advisories-not-patched, 03-mpwxautomate-software-tab, 04-security-feed-tab-count, 05-device-installed-software-section, 06-licensed-app-licences).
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