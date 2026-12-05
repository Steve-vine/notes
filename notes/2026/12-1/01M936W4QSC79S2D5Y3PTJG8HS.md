---
id: 01M936W4QSC79S2D5Y3PTJG8HS
created: 2026-12-05T13:39:08.665326Z
updated: 2026-12-05T13:39:34.756238Z
type: task
title: Filter-bar finishing touches, round 2 (page actions out of filter rows, Event log dates, result bar meets the table)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2457
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Fix-forward on COM-2449/2450**, found in pre-UAT on staging 850b3a4af (5 Dec).

## Fix
1. **Admin ▸ Files:** "Check files exist" sits at the right of the result bar. Move it to the page header.
2. **An asset's Software tab** (Inventory ▸ an asset ▸ Software): "Add software" sits at the right end of the views row. Put it where the asset's other tabs put their actions.
3. **Event log:** a range from an old link reads "From 2026-12-01 to 2026-12-02". Show it as dates, like Incidents ("1 Dec 2026 to 2 Dec 2026"). Also give the Event log a result bar with its count, like Activity.
4. **Evidence ▸ By framework:** the line "CIS Controls v8.1 · at IG3 · Open the framework" sits between the result bar and the table. Fold it into the result bar, as SAP Coverage does, so the bar sits on the table.
5. **A 10 to 14 px gap between the result bar and the column header** on Scripts, a workflow's runs, an audit's Requests and Findings, Server agent and the DDQ questions card. The result bar should meet the table with no gap, as on Posture and Vendors.
6. **Data subject requests ▸ Disclosures:** the views (Disclosures log | Requests to disclose) get counts, like every other views row.
7. **Content:** the search hint is cut off at 1100 px ("Search content by name, summary or"). Shorten it to fit 280 px.
8. **Link existing evidence:** setting Added should show Clear filters.

## Done when
- On staging each reads as above, in light and dark.
- The conventions test catches a page action inside a filter row or result bar where it can.
- The screens' Vitest is updated and passes.

Independent; frontend only unless the Disclosures counts need the server (then say so on the PR).