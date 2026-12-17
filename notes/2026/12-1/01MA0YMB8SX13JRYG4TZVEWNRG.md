---
id: 01MA0YMB8SX13JRYG4TZVEWNRG
created: 2026-12-17T02:52:17.561354Z
updated: 2026-12-17T02:52:20.388764Z
type: task
title: A technology asset's page shows Internet-facing (Yes / No / Not known, and where it came from) in Hosting and access, not only on the owner portal
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2591
sprint: szastez
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found in the sprint 141 pre-UAT of **COM-2586** (staging fffb4e7a8, 17 Dec, E2E Test Company, AST-71).

## What's wrong
COM-2586's Done when says every technology asset shows Internet-facing (Yes / No / Not known) and where it came from. The edit window has the field ("As discovery finds / Yes / No", with "Discovery found: …"), but the answer only shows on the owner portal's Hosting / Resilience card. The Inventory asset page itself (Overview ▸ Hosting and access) doesn't show it at all.

## After the fix
- Overview ▸ **Hosting and access** has an **Internet-facing** fact, e.g. "Yes, from discovery (web-1)", "No, entered" or "Not known".
- When it's Not known, a line under it says "An exploited Critical gets 7 days, not 2".

## Done when
- [ ] AST-71 on staging shows Internet-facing in Hosting and access, reading "Not known" with the 7-days line.
- [ ] Setting it to Yes in the edit window makes it read "Yes, entered", and the line goes.

## Notes
Front end only, independent: `inventory/TechnologyOverview.tsx` `HostingAccessCard` gains the fact. The API already returns `internet_facing_words` and `internet_facing_answer`.