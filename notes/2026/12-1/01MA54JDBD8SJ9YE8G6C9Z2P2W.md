---
id: 01MA54JDBD8SJ9YE8G6C9Z2P2W
created: 2026-12-18T17:53:03.341893Z
updated: 2026-12-18T20:07:36.978433Z
type: task
title: Software with no support date reads "Support unknown" in its Support pill and filter chip, not "Not recorded" (COM-2622 fix-forward)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2629
sprint: szastez
comments:
- id: 01MA55RYMCQ0Z3MTRY5STKRS98
  author: Steve Vine
  at: 2026-12-18T18:14:06.220619Z
  text: |-
    Done: merged to main in PR #2618 (18 Dec, 18:13). It is not on staging yet; it goes out with COM-2628 once that's in Review.

    What changes for people:
    - Software with no support date reads **Support unknown** in its Support pill in three places: Software assets, a technology asset's Software tab, and a Software entry's Support card. It used to say "Not recorded", which didn't match the filter COM-2622 added.
    - A technology asset's Software tab names its filter chip "Support unknown".
    - A technology asset's own support (the worst of itself and its software) still reads "Not recorded", as COM-2622 scoped it.

    Checked: frontend typecheck, lint and prettier, and 597 Inventory and software page tests. CI went green.
- id: 01MA5C8SRJHW852R3RD02Z9KA5
  author: Steve Vine
  at: 2026-12-18T20:07:36.978235Z
  text: |-
    Pre-UAT on staging (d30745452, which includes this fix), E2E Test Company, as E2E Admin A: **Passed**.

    1. AST-32 web-1 ▸ Software: the filter chip reads **Support unknown 3**, and PHP, FortiOS and FortiManager each read "Support unknown" in the Support column. ✓
    2. Inventory ▸ Software assets ▸ **Support unknown 7**: all 7 rows read "Support unknown" (COM-2380 app, Payroll Portal, FortiManager, FortiOS, SQL Server 2016, PHP, Windows Server 2019). ✓
    3. SFT-15 PHP 8.2.20 ▸ Overview: the Support card reads "Support unknown". ✓

    The technology assets' own support (Technology assets list) still reads "Not recorded", as COM-2622 scoped it.

    COM-2622's defect is fixed with this.

    Screenshots: ~/compass-uat/141/COM-2629/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in Claude's pre-UAT pass of sprint 141 on staging (0f011a10d), 18 Dec 2026.

## What's wrong
COM-2622 renamed software with no support date to **Support unknown**, and the register's filter and the Overview use the new name. But the Support pill on each row still reads **Not recorded**, in all three places the task named:
- Inventory ▸ Software assets, the Support column (e.g. Support unknown ▸ 7 rows, each reading "Not recorded")
- a technology asset's Software tab, whose filter chip is also still "Support not recorded"
- a Software entry's own page, the Support card

Screenshots: `~/compass-uat/141/COM-2622/`.

## What people see after the fix
- A row or card for software with no support date reads "Support unknown", dimmed as before, wherever the software Support pill appears.
- A technology asset's Software tab's filter chip reads "Support unknown".
- A technology asset's own support (worst of itself and its software) is untouched; it still reads "Not recorded", as COM-2622 scoped.

## Done when
- [ ] Software assets ▸ Support unknown lists rows reading "Support unknown"
- [ ] A technology asset's Software tab shows "Support unknown" in the column and on the filter chip
- [ ] A Software entry with no date shows "Support unknown" on its Support card

## Notes
- `inventory/SoftwareSupportPill.tsx` hard-codes "Not recorded" instead of `SOFTWARE_SUPPORT_LABELS.not_recorded`; `inventory/SoftwareTab.tsx:230` has the chip label. Frontend only, **independent**.