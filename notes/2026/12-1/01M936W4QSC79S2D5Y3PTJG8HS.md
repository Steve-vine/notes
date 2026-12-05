---
id: 01M936W4QSC79S2D5Y3PTJG8HS
created: 2026-12-05T13:39:08.665326Z
updated: 2026-12-05T15:13:57.091277Z
type: task
title: Filter-bar finishing touches, round 2 (page actions out of filter rows, Event log dates, result bar meets the table)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2457
sprint: s5b5ggc
comments:
- id: 01M939QKTABJA14YKZNQ815RBQ
  author: Steve Vine
  at: 2026-12-05T14:29:05.994825Z
  text: |-
    Built and merged: PR #2455 (squash 37dca109a). Frontend only, no migration. The first run was blocked by the security scan (a pattern built from a variable in the new conventions test); that was rewritten, and it was then green.

    What people now see:
    1. Admin ▸ Files: "Check files exist" is in the page header while the Files tab is open ("There are no files to check." when there are none).
    2. An asset's Software tab: the list sits in an "Installed software" card with Add software in its heading, as on the asset's other tabs.
    3. Event log: an old link's dates read "1 Nov 2026 to 30 Nov 2026" (or "Since …" / "Until …"), as on Incidents. There's a result bar worded like Activity's: "Every event in Compass", or "Events that match these filters" (neither log is counted on the server, so words, not a number).
    4. Evidence ▸ By framework: "… · at IG3 · Open the framework" follows the count in the result bar, so the bar sits on the table.
    5. The result bar meets the table with no gap on Scripts, a workflow's runs, an audit's Requests and Findings, Server agent and the DDQ questions card.
    6. DSR ▸ Disclosures: both views carry a count of what each list holds (excluding logged in error), matching its "of N". The old "Requests to disclose (3)" counted only open ones; say if you want that back.
    7. Content: the search hint is "Search name, summary or tag", which fits.
    8. Link existing evidence: Clear filters appears once anything is set, Added included.
    Extra: Inventory ▸ Discovered ▸ Software's "Showing the first N" notice is now in the result bar ("· showing the first N: narrow the list to see the rest").

    The conventions test now fails on a button in a list's filter rows (beside the views, in the filter row, or in the result bar outside its bulk area). The IA brief's filter-bar section notes it.

    Pre-UAT: after the next staging deploy, light and dark.
- id: 01M93C9QV38X78C68QATYBZJT4
  author: Steve Vine
  at: 2026-12-05T15:13:57.09109Z
  text: |-
    Pre-UAT on staging 37dca109a (5 Dec, E2E Admin A): PASSED, all eight plus the extra, light and dark.
    1. Admin ▸ Files: "Check files exist" is in the page header (not pressed).
    2. AST-37 ▸ Software: an "Installed software" card with Add software in its heading.
    3. Event log: the old ?since=2026-12-01&until=2026-12-02 link reads "When 1 Dec 2026 to 2 Dec 2026", with the result bar "Events that match these filters" ("Every event in Compass" with none set); 0 px gap.
    4. By framework: "153 framework controls · CIS Controls v8.1 · at IG3 · Open the framework" in the result bar; 0 px gap.
    5. The result bar meets the table at 0 px, measured in both themes, on Scripts, a workflow's runs (CHC-2), AUD-1 Requests and Findings, Server agent and the DDQ-9 questions card.
    6. DSR Disclosures: both views carry counts ("Disclosures log 0 | Requests to disclose 0"). Couldn't check a count above 0: no staging company has any disclosures.
    7. Content's hint "Search name, summary or tag" fits at 1100 px.
    8. Link existing evidence: Clear filters appears once Added is set and puts it back behind More filters.
    Extra: Test Company's Discovered ▸ Software reads "695 pieces of software · showing the first 500: narrow the list to see the rest" in the result bar; 0 px gap.
    At 1100 px nothing overlaps or runs off the edge.
    Screenshots: ~/compass-uat/sprint-136/COM-2457/recheck-*.
assignee: steve
label:
- bug
priority: low
task_status: review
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