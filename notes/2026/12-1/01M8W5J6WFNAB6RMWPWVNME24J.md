---
id: 01M8W5J6WFNAB6RMWPWVNME24J
created: 2026-12-02T20:01:33.583374Z
updated: 2026-12-02T20:01:35.665963Z
type: task
title: 'Inventory ▸ Technology gets a Vulnerabilities column: a pill for the most severe open vulnerability on each asset (Critical, High, Medium, Low), linking to them'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2370
sprint: s5b5ggc
assignee: steve
label:
- feature
priority: medium
task_status: backlog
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