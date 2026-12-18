---
id: 01MA4QDY6VWACR03446RCGV6M1
created: 2026-12-18T14:03:25.275393Z
updated: 2026-12-18T20:07:39.004515Z
type: task
title: 'Software assets: Out of support shows only software whose support has ended; software with no recorded date gets its own "Support unknown" filter'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2622
sprint: szastez
comments:
- id: 01MA4YDXASC6H9F69DR587VCR6
  author: Steve Vine
  at: 2026-12-18T16:05:44.409506Z
  text: |-
    Done: merged to main in PR #2612 (18 Dec, 16:05). It is not on staging yet; it goes out with the rest of sprint 141.

    What changes for people:
    - The Software assets support filters are now Mainstream support, Supported (no end date), Extended support, Out of support and Support unknown. Out of support lists only entries whose support has ended. Support unknown lists those with no date recorded. Each shows its own count, and the two add up to what Out of support showed before.
    - An entry with no date reads "Support unknown" in its Support pill: in the register, on a technology asset's Software tab, and on the entry's own page. Polaris uses the same words.
    - Overview ▸ Software by support status shows Support unknown as its own grey line, and "(of which N not recorded)" is gone. Each line opens the filter it counts, so Out of support from the Overview lands on the same list as the filter.

    Left as it was, as the task asked: the technology register's support filter, an asset's own support (worst of itself and its software) and the "not known to be in support" summary figures. Technology assets ▸ "Carries out-of-support software" never counted software with no date, so it needed no change.

    COM-2619 shrinks the Support unknown list too: once it's released, the products it now knows fill in at the daily support refresh.

    Checked: lint, types, the full backend unit suite (6,032 passed), the register, figures and Polaris integration tests, and the frontend typecheck, lint and tests (593 passed). CI went green.
- id: 01MA5534NM7H0CZPHFVHJRC99T
  author: Steve Vine
  at: 2026-12-18T18:02:11.50799Z
  text: |-
    Pre-UAT on staging (0f011a10d), E2E Test Company, as E2E Admin A: **Failed**, fixed forward in COM-2629.

    What I did and saw:
    1. Inventory ▸ Software assets: the support filters read All 18, Mainstream support 4, Supported, no end date 0, Extended support 3, Out of support 4, Support unknown 7. They add up.
    2. Out of support lists only the 4 whose support has ended: .NET 8, SQL Server 2014, Windows Server 2003, Windows 11 23H2. All read Out of support. ✓
    3. Support unknown lists the 7 with no date. ✓ But each of those rows still reads **"Not recorded"** in its Support column. ✗
    4. Overview ▸ Software by support status shows Support unknown as its own grey line (9, deployed or not), and Out of support reads 5. Clicking the 5 opens the filter showing 5. ✓
    5. A technology asset's Software tab (AST-32 web-1) still reads "Not recorded" in the column, and its filter chip says "Support not recorded". ✗ A Software entry's Support card does the same (it uses the same pill). ✗

    Cause: the shared software support pill had "Not recorded" hard-coded. COM-2629 (PR #2618) makes all three read "Support unknown" and renames the chip.

    Screenshots: ~/compass-uat/141/COM-2622/
- id: 01MA5C8VQWJB2D6QH86W9PX69Y
  author: Steve Vine
  at: 2026-12-18T20:07:39.004293Z
  text: 'Re-check after fix-forward COM-2629 on staging d30745452: the defect is gone. Software with no support date now reads "Support unknown" in the Software assets list, on a technology asset''s Software tab (chip included) and on a Software entry''s Support card. The rest of this task passed earlier, so it now passes in full. Screenshots: ~/compass-uat/141/COM-2629/'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve testing Inventory on production (v0.52.0), 2026-12-18.

## What's wrong
On Inventory ▸ Software assets, the **Out of support** filter also lists every entry whose support is **Not recorded**. On moneypenny that's 53 entries really out of support plus 130 with no date, mixed together. The real problems (Windows Server 2003 R2, SQL Server 2012 Native Client, the retired Monitoring Agent) are buried among agents and apps that simply have no published date. There's also no way to list just the ones that need a date.

The Overview's "Software by support status" panel does the same thing: its Out of support figure includes Not recorded, with "(of which N not recorded)" after it.

This was deliberate (COM-685: "not known to be in support" counts as out of support). It made sense when most software had dates. Now the register holds many products that publish none, and the rule hides the real out-of-support list.

## What people see after the fix
- **Software assets** has these support filters:
  - **Out of support**: only entries whose support has ended
  - **Support unknown**: entries with no support date recorded
  - Mainstream support and Extended support, unchanged
- Each filter shows its own count. Out of support and Support unknown add up to what Out of support shows today.
- A row with no date reads **Support unknown** in its Support pill, matching the filter, instead of "Not recorded".
- **Overview ▸ Software by support status** shows Support unknown as its own line and colour (grey), not folded into Out of support.
- Opening Out of support from the Overview, or from a link, lands on the same list the filter shows.

## Done when
- [ ] On production, Software assets ▸ Out of support lists only entries whose support has ended (53 today), with none reading Support unknown
- [ ] Software assets ▸ Support unknown lists the entries with no date (130 today)
- [ ] The Overview panel shows Support unknown separately, and its Out of support figure matches the filter's count
- [ ] Rows with no date say "Support unknown" everywhere the Support pill appears (Software assets, a technology asset's Software tab, the entry's page)

## Notes
- The merge is in `pages/InventoryPage.tsx`, where the comment reads "Out of support takes Not recorded with it, as the filter always has". `SOFTWARE_SUPPORT_FILTER_LABELS` in `inventory/labels.ts` has only mainstream / extended / out. `GET /software-assets?support=` accepts only those three (`api/v1/software_assets.py`), so add `not_recorded`, and make `out_of_support` mean ended only. The Polaris list tool already separates them (support=not_recorded).
- `inventory/OverviewTab.tsx` `SoftwareSupport` adds `not_recorded` into the `out_of_support` chip ("the COM-685 rule").
- **Scope: the Software register's filter, counts and label only.** Leave alone the technology asset's own support (ADR 0150: worst of itself and its software) and the "not known to be in support" summary figures (`inventory_summary.py`), unless Steve says otherwise. Check whether Technology assets ▸ "Carries out-of-support software" also counts Not recorded software, and say so in the PR.
- Changes the meaning of an existing API filter value, so it's probably **on the chain** (OpenAPI/schema.d.ts change); no migration.
- COM-2619 (looking up more support dates) will shrink the Support unknown list over time; the two are independent.
