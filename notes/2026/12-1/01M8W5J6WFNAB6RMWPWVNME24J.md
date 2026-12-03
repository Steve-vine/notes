---
id: 01M8W5J6WFNAB6RMWPWVNME24J
created: 2026-12-02T20:01:33.583374Z
updated: 2026-12-03T02:58:57.448104Z
type: task
title: 'Inventory ▸ Technology gets a Vulnerabilities column: a pill for the most severe open vulnerability on each asset (Critical, High, Medium, Low), linking to them'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2370
sprint: s5b5ggc
comments:
- id: 01M8WNAA6BJAT7ZFRJEDGNXX25
  author: Steve Vine
  at: 2026-12-03T00:36:52.043278Z
  text: |-
    Merged: PR #2384 (adf96c789), 3 Dec 00:36. No migration: worked out when the list is read, so never stale. The API gains one value and one filter.

    What people now see
    - Inventory ▸ Technology has a Vulnerabilities column (after Classification) for anyone who can see vulnerabilities: one pill for the asset's most severe open vulnerability, in the Vulnerabilities screen's colours, with how many of that severity are open ("Critical · 3"). Hovering lists every open severity ("3 critical · 1 low").
    - Nothing open = empty cell. Fixed, accepted, false positive and logged-in-error don't count.
    - Clicking the pill opens Vulnerabilities ▸ Register filtered to that asset's open ones.
    - Sortable: Critical first (more of them first), then High, Medium, Low, Informational, then none.
    - Filter "Vulnerabilities": Critical, High or above, Any open, None; kept in the address like the other filters.
    - The asset page's Vulnerabilities fact reads the same value.
    - Polaris: the technology asset list returns each asset's open vulnerabilities and can filter on them.
    - Someone without the right to see vulnerabilities gets no column, no filter, and no value from the API (User Portal too).
    - The list reads it in one query however many assets there are (a test pins this).

    For Steve: Informational counts as the lowest severity, so an asset with only informational open ones shows a grey "Informational" pill and counts under "Any open", matching the asset page and Vulnerabilities screen. Say if you'd rather it showed nothing.
- id: 01M8WXEFS8RA0P7DNT7AD62M90
  author: Steve Vine
  at: 2026-12-03T02:58:57.447928Z
  text: |-
    Pre-UAT: **Passed** (staging 89428eb1b, E2E Test Company, as E2E Admin A; E2E Admin B to accept one)

    - **Pills:** E2E UAT4 1777 second host (open Critical, Medium and Low) shows a dark red "Critical · 1"; hovering reads "Open: 1 critical · 1 medium · 1 low". E2E UAT4 1777 app-cluster (only Medium) shows "Medium · 1". srv-rig-ubuntu shows "Critical · 2": its fixed one and its false positive aren't counted. Assets with nothing open show an empty cell. The three "E2E pre-UAT 1757" hosts have only fixed ones and show nothing. test-admin.e2e-uat4.example has only a logged-in-error one and shows nothing.
    - **Accepted only:** I made "COM-2370 pre-UAT accepted-only host" (AST-76) and recorded one Low on it (VUL-105). The list showed "Low · 1" straight away. E2E Admin B accepted it, and the cell went empty.
    - **Click:** srv-rig-ubuntu's pill opens Vulnerabilities ▸ Register filtered to System srv-rig-ubuntu, State Open (37), which is 39 minus the fixed one and the false positive.
    - **Sort:** Critical first, more of them first (3, 2, 1, 1), then High (2, 1…), Medium, Low, then the assets with none.
    - **Filter:** Critical gives 4 assets, High or above 8, Any open 12, None 18. 12 + 18 = the 30 production assets. The choice is kept in the address, and after a reload the button still reads "High or above" with the same 8 rows.
    - **Polaris** (staging connector, read-only): the technology asset list returns open_vulnerabilities for each asset (most severe, how many of that severity, and open in all: srv-rig-rocky Critical / 3 / 35). Filtering on critical returns the same 4 assets as the screen.
    - Nothing else on the list changed. With 32 assets the page loads as quickly as before.

    For Steve (from the build comment, not a defect): Informational counts as the lowest severity and shows a grey pill.

    Screenshots: ~/compass-uat/sprint-136/COM-2370/ (01-list-column, 02-hover-critical-and-low, 03-filter-high-or-above-after-reload, 04-pill-opens-register-filtered, 05-accepted-only-empty-cell).
    Left in E2E Test Company: technology asset AST-76 "COM-2370 pre-UAT accepted-only host" and its accepted VUL-105 "COM-2370 pre-UAT accepted-only".
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Independent** (likely screen + list response only; worked out, not stored, so no migration expected). Asked for by Steve while testing production, 2 Dec.

## What Steve wants
A new **Vulnerabilities** column on Inventory ▸ Technology. For each asset it shows **one pill: the most severe vulnerability the asset still has open**, Critical, High, Medium or Low, in the same colours the Vulnerabilities screen uses for severity.

- **Which count:** vulnerabilities recorded against that asset (as a system) that are still open. Fixed, false positive and logged-in-error ones don't count. *Assumption:* accepted ones (a decision has been made) don't count either. If an asset has only accepted ones, it shows nothing rather than a pill. Steve can change that in review.
- **No open vulnerabilities:** the cell is empty, not "None", so the column reads at a glance.
- **How many:** the pill may carry the count of that severity (e.g. "Critical · 3") if it fits the column without truncating. Pills never truncate (Screen conventions). Otherwise a tooltip or the linked list gives the numbers.
- **Clicking the pill** opens Vulnerabilities filtered to that asset, showing its open ones.
- **Sortable** (screen-conventions test): sorting puts Critical first, then High, Medium, Low, then assets with none.
- **Filter:** a Vulnerabilities filter like the existing Support filter: Critical, High or above, Any open, None. It's URL-backed like the other list filters.
- **Polaris:** the technology asset list returns the same most-severe-open value per asset, and can be filtered by it ("which servers have a critical vulnerability?").
- It stays correct as vulnerabilities are raised, fixed or accepted (no stale value).

## Done when
- In E2E Test Company, an asset with an open Critical and an open Low shows a Critical pill. One with only Medium shows Medium. One with none shows an empty cell. One with only accepted or fixed ones shows nothing.
- Clicking a pill lands on Vulnerabilities filtered to that asset.
- Sorting and the new filter behave as above, and the filter survives a reload (URL).
- Polaris's technology asset list returns and filters on it.
- Nothing else on Inventory ▸ Technology changes, and the list loads no slower on a company with many assets.