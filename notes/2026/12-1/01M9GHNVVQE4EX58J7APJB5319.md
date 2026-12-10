---
id: 01M9GHNVVQE4EX58J7APJB5319
created: 2026-12-10T17:58:04.919199Z
updated: 2026-12-10T17:58:04.919199Z
type: task
title: Opening a page directly shows "Select a company…" and no company picker for a few seconds while the company list loads; show it loading instead
assignee: steve
task_status: todo
priority: low
label: bug
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2522
---
Seen during sprint 140 pre-UAT on staging edb9fb675 (10 Dec, E2E Admin A). Not caused by sprint 139 or 140: the message dates from COM-665.

## What's wrong
Opening /inventory?tab=devices (or ?tab=technology, or a Collection integration's page) directly, or reloading it, sometimes shows "Inventory — Select a company to see its inventory." with **no company picker in the top bar** for a few seconds. Then the picker and the page appear by themselves. Every API call returned 200, and the console showed no errors; the person's last company is known (`last_company_id`). It reads as if no company is chosen and there's nothing to choose from, when the list just hasn't arrived.

## Done when
- [ ] While the company list is loading, pages show their loading state (and the top bar a placeholder for the picker), not "Select a company…".
- [ ] "Select a company…" appears only when the list has loaded and none is chosen.
- [ ] If loading the companies is slow at start-up, find out why.

Independent.