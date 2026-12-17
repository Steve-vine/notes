---
id: 01MA0YMB8SX13JRYG4TZVEWNRG
created: 2026-12-17T02:52:17.561354Z
updated: 2026-12-17T03:22:22.312307Z
type: task
title: A technology asset's page shows Internet-facing (Yes / No / Not known, and where it came from) in Hosting and access, not only on the owner portal
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2591
sprint: szastez
comments:
- id: 01MA0ZQR91DEY09NVF9Z390CKH
  author: Steve Vine
  at: 2026-12-17T03:11:37.761528Z
  text: |-
    Done — merged in PR #2581 (a0f0809f7). Front end only, no migration and no API change.

    On a technology asset's Overview, **Hosting and access** now has **Internet-facing**: "Yes, from discovery (web-1)", "No, entered" or "Not known". When it's Not known, a line under it reads "An exploited Critical gets 7 days, not 2".

    Checks: two new page tests (Not known with its line; Yes, entered without it), the asset page's 65 tests, the inventory and screen-convention tests (418), and tsc, eslint and prettier. CI was green before the merge.
- id: 01MA10BDQ81CZX78154VGM3DNY
  author: Steve Vine
  at: 2026-12-17T03:22:22.312077Z
  text: |-
    Pre-UAT (staging e74cd8bfe, 17 Dec, E2E Test Company, E2E Admin A): **Passed**.

    - **AST-71 ▸ Overview ▸ Hosting and access:** "Internet-facing · Not known · An exploited Critical gets 7 days, not 2". ✔
    - **Set to Yes:** after Edit ▸ Internet-facing ▸ Yes ▸ Save it reads "Yes, entered", and the 7-days line is gone. ✔
    - **Put back:** I set it back to "As discovery finds" and it reads Not known again.

    Screenshots: ~/compass-uat/sprint-141/COM-2591/
assignee: steve
label:
- bug
priority: high
task_status: review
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