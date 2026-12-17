---
id: 01MA2BB8PD55K1KQ8HYKBWAZS9
created: 2026-12-17T15:53:45.933466Z
updated: 2026-12-17T19:15:14.048513Z
type: task
title: Access Control's remaining list tabs use the standard list view with the fixed bottom bar and paging (Role matrix, Requests, Validation, Recertification, Coverage, Reports, Conditional Access)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2596
sprint: s7jttha
comments:
- id: 01MA2KYDR0KGYNYGFFTCCFF6PW
  author: Steve Vine
  at: 2026-12-17T18:24:02.304462Z
  text: |-
    Built and merged: PR #2588.

    - All seven tabs (Role matrix, Requests, Validation, Recertification, Coverage, Reports, Conditional Access) are now the standard list: headings and filters stay put, the rows scroll, and the fixed bar at the bottom has the position, pages and Per page.
    - The page is in the address, so a refresh or Back returns to it. Changing a filter, search or sort goes to page 1.
    - Validation shows one list at a time: Expedited, Unrequested, Adopted, Recorded, each with its count. It opens on the first with something waiting. Actions, notifications and Polaris link straight to the right list, and old links still work.
    - Conditional Access has Policies and Exclusions views, a search, and filters for state, policy and whether a reason has been given.
    - Recertification and Coverage gain a search, and Coverage a Kind filter.
    - On a phone each list folds its columns into one, with labels, so nothing pans sideways. The tab strip also ran slightly off the edge on Conditional Access; that is fixed.

    Two small changes to notice: in Recorded changes you click the group's name to open it (there was a View group button), and a report group that runs onto the next page repeats its heading.
- id: 01MA2PW5G04XMWBNEWF11ZRHSV
  author: Steve Vine
  at: 2026-12-17T19:15:14.048185Z
  text: |-
    Pre-UAT on staging (39a49677d), 17 Dec, as E2E Admin A.

    PASSED on a desktop: all 12 lists across the seven tabs keep the bar at the foot of the window. On Requests (254), the page survives a refresh and Back, sorting or searching returns to page 1, Per page 100 works, and the 15-second refresh keeps your place. The link Actions uses opens Validation on Unrequested changes, and an old link to the Adopted list still works.

    FAILED on a phone: Coverage was 15px too wide, because a group name with no spaces couldn't wrap. Fixed in COM-2606 for every list in Access Control, to be checked once that is on staging.

    COULDN'T CHECK: the buttons that change real records (adopt or reverse a change, accept or dismiss a suggestion, explain an exclusion). The directory behind staging is the real one, so I didn't press them. They are covered by the automated tests.

    Screenshots: ~/compass-uat/sprint-142/COM-2596/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve, 17 Dec 2026.

## What's wrong
Access Control's tabs don't all show their lists the same way. **Users, Groups, Shared Mailboxes and Directory Roles** have the standard list: filters and column headings stay put, the rows scroll, and a fixed bar at the bottom has the count, page numbers and Per page. The other seven tabs with lists show every row in one long scroll with no bottom bar:

| Tab | Today |
|---|---|
| Role matrix | Standard filters, no paging |
| Requests | Standard filters, no paging (over 260 requests on production, and growing) |
| Validation | Four lists stacked on one scrolling page, three of them with no column headings |
| Recertification | Schedules and Instances, neither paged |
| Coverage | Proposals list under the coverage figure, no filters or paging |
| Reports | Standard filters, no paging |
| Conditional Access | Policies and Exclusions stacked on one scrolling page, no filters or paging |

## What people see after the fix
Every one of those lists looks and works like Users:
- The filter bar, result count and column headings stay put; only the rows scroll.
- The fixed bottom bar shows "1–50 of 262", Previous, page numbers, Next, and Per page (50, 100, 200, 500), remembered for each person and list.
- The page is in the address. Changing a filter, the search or the sort goes back to page 1.
- Every column sorts, and sorting covers the whole list, not just the page showing.

Tab by tab:
- **Role matrix, Requests, Recertification (Schedules and Instances):** add the bottom bar and paging. Existing filters, views and counts stay as they are and count the whole list. Recertification's two lists also get a search.
- **Reports:** the same, keeping the "Standard reports" and "Written here" headings. A group that runs onto the next page repeats its heading there, with the group's full count.
- **Validation:** one list at a time, chosen with views along the top: **Expedited changes, Unrequested changes, Adopted changes, Recorded changes**, each with its count. It opens on the first view that has something waiting. Each list gets proper columns instead of text stacked in one cell:
  - Expedited: as today (Change, Requested & executed by, Justification, Validation due).
  - Unrequested: Change, Object, Changed by, Observed, Validation due, and its buttons. A reversal someone has been told to make still shows its instruction.
  - Adopted: Change, Object, Changed by, Observed, Adopted by, Adopted on, Reason. "Adopted automatically" still shows.
  - Recorded: Change, Object, Group, Changed by, Observed, and which trusted account, if any.
- **Conditional Access:** views for **Policies** and **Exclusions**, each with its count, a search, and a filter for State (Policies) and for Policy and Explained / Not explained (Exclusions).
- **Coverage:** the coverage figure stays at the top; Proposals below it gets a search, a filter for the kind of proposal, and the bottom bar.

## Done when
- [ ] All seven tabs have the fixed bottom bar, with paging and Per page, and their headings and filters stay put while the rows scroll.
- [ ] The count in the bar matches the filtered list. Filters, views and sorting work on the whole list, not only the page showing.
- [ ] The page is in the address, so a refresh or opening an item and going back returns to the same page. Changing a filter, search or sort goes to page 1.
- [ ] Validation and Conditional Access show one list at a time, with counts on their views. The chosen view is in the address, so it can be linked to.
- [ ] Actions and emails that link to Validation open the right view for what they're about.
- [ ] Everything that can be done on these tabs today still can be: validate, adopt, reverse, explain an exclusion, accept or dismiss a proposal, trigger a schedule, open a review from its own link.
- [ ] Nothing pans sideways on a phone.
- [ ] The screen-conventions test passes, and each tab's tests cover paging, and filters returning to page 1.

## Notes
- **Assumptions:** Admin is left as it is (settings, not a register: `brief/information-architecture.md` says configuration tables keep scrolling). Access Graph isn't a list. Lists inside a role, directory role, mailbox or review's own page are not included.
- **Independent:** frontend only, no migration, no API change. All seven load their whole list today with no limit, so `pageRows(rows, paging)` in the browser is enough. If Requests or Recorded changes becomes slow to load, paging them on the server is a separate task.
- **Pattern:** the kit's `PageBar` in `ScreenFrame.Footer` with `usePaging('access.<list>')`. `access/UsersPage.tsx` is the nearest example; `brief/information-architecture.md` → *The page bar* and *The filter bar* are the rules.
- **Files:** `access/RolesPage.tsx`, `RequestsPage.tsx`, `ValidationPage.tsx`, `RecertPage.tsx` (`SchedulesTab`, `InstancesTab`), `CoveragePage.tsx`, `ReportLibraryPage.tsx`, `ConditionalAccessPage.tsx`.
- Page after sorting and filtering (`useClientSort` first, then `pageRows`). Requests refreshes every 15 seconds: that must not move the page or the scroll position.
- **Validation:** keep the existing address keys working (`adopted-q`, `recorded-q`, `recorded-group`, and the `group` / `user` pop-ups). Give each view its own offset key, or reset it when the view changes. `AutoAdoptBanner` stays above the list. Links come from `core/actions/access.py:385`, `core/notification_links.py:34` and `assistant/tools/access_validation.py:71`; adding the view to those addresses is a text change, not an API change.
- Recertification renders a `ScreenFrame` inside a `ScreenFrame` (the Schedules / Instances switch): check the bar sits at the foot of the screen.
- COM-2595 (same sprint) changes the wording after a role save on the role page, not these lists.
