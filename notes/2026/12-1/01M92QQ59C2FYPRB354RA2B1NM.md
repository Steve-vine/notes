---
id: 01M92QQ59C2FYPRB354RA2B1NM
created: 2026-12-05T09:14:16.748062Z
updated: 2026-12-05T13:39:14.563314Z
type: task
title: Posture lists use the standard filter bar
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2448
sprint: s5b5ggc
blocked_by:
- 01M92QP7VRMSKYS7HTRF3RCF99
comments:
- id: 01M92Z2HJAJTCY5D0VZJ99GWCK
  author: Steve Vine
  at: 2026-12-05T11:22:49.801621Z
  text: |-
    Built and merged: PR #2447 (squash 09ede2a66). Frontend only, no migration.

    What people now see:
    - Risks: status chips are views. There's a new search (ref or title) plus Business service. The result bar reads "5 risks" / "2 of 5 risks match" with Owned by me and Exception to a control. The summary cards stay above.
    - Gaps: status views; search, Domain, Tier, Owner, Status (several at once); count and Owned by me in the result bar.
    - Exceptions: state views; Domain, Owner, Approver and Clear filters. Export CSV stays in the page header.
    - Continuity: Service/Function, Flag and Owner in one row; Only flagged and the systems count in the result bar.
    - Assessments queue: status views, on the full list and in the narrow queue beside an open control. The row has search, Domain, Framework, Tier, Maturity. Initiative sits behind More filters (1) and shows in the row once set, by a link or an initiative's Assess button. Owned by me and Excepted are switches.
    - Compliance: Period is the views; Measure, the framework's level and Tier form the filter row.
    - Initiatives and the Registers list: My initiatives, Active only and Archived are switches beside the count.
    - SAP Schedule: List / Timeline / Calendar is row 1. Below it come search, Type, Status, Owner. The result bar has Overdue only, Older done entries (list only) and Owned by me, then Show other Compass reviews (timeline and calendar only, moved from beside the legend).
    - SAP Coverage: All / Has activity / No activity with counts is row 1. Framework is a filter (always has a value; × goes back to the first). The result bar reads "N requirements" with not-applicable hidden and the level.
    - A register's Entries: Export, Import and Add entry are in the register's header while Entries is open. One filter per field: five in the row, the rest behind More filters. "As at Today" is a dropdown (a past day shows with × to go back). Incomplete, Archived and Only entries for <company> are switches. Columns is at the far right.
    - Risk assessments: Kind and Status, count in the result bar. Actions: type chips are views; My actions, Upcoming only, Overdue only and This company only are switches.

    Decisions for Steve:
    - SAP's List / Timeline / Calendar is row 1 because it's the Schedule's only view group and decides what's below. The IA brief now says so.
    - Entries header order: Export, Import, Add entry, then Print, Mark as reviewed, Archive. That puts two filled buttons side by side; say if you'd like a different order.
    - "N of M match" appears only where the total is honest. Where the server already narrows the list (queue Domain/Framework/Tier, Risks' service and switches), it says "N controls match" or "N risks".

    Pre-UAT on staging: light/dark on every screen, narrow-window wrapping (Gaps, queue, Entries), the As at date picker.
- id: 01M936WAG3DBN8CCJBW00B1YQK
  author: Steve Vine
  at: 2026-12-05T13:39:14.562924Z
  text: |-
    Pre-UAT on staging 850b3a4af (5 Dec, E2E Admin A): PASSED.

    - Gaps, Risks, Exceptions, Continuity, Assessments, Compliance, Initiatives, SAP Schedule (list and timeline), SAP Coverage, Registers, a register's Entries, Risk assessments and Actions all show views, then filters, then the result bar with switches. No chip row, checkbox or action is left in a filter row.
    - Gaps: search "E2E" plus Tier Essential → ?q=E2E&tier=essential, "206 of 213 gaps match", Clear filters. Refresh and open-a-gap-then-Back keep the filters. At 1100 px the row stays on one line.
    - Assessments: More filters (1) holds Initiative. The narrow queue beside an open control wraps its views to three lines, which reads acceptably.
    - Entries: Export, Import and Add entry in the register's header; Columns at the far right. As at 1 Dec → ?as_at=2026-12-01, "As at 1 Dec 2026 ×" and the "Showing the register as it stood on 1 December 2026 · Back to today" banner; it survives refresh. Fine at 1100 px.
    - Compliance: choosing a framework as Measure adds "CIS Controls level IG3 · working towards" and removes Tier; the gauge's legend stays.
    - SAP: List | Timeline | Calendar is row 1; Timeline swaps in "Show other Compass reviews".
    - Light and dark fine on every screen.

    Observations for Steve (not defects):
    - Gaps' default "All open" view shows Status "New, In progress +2" as a set filter with ×, without Clear filters (the view sets the status).
    - Assessments' search says "Filter by ref or title" where others say "Search…".
    - Owner reads "All" on Entries but "Anyone" elsewhere.
    Screenshots: ~/compass-uat/sprint-136/COM-2448/ (41).
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**From Steve, 5 Dec.** This rolls out the standard filter bar from COM-2446 to the posture screens. The design, the rules and Steve's four decisions are on COM-2446 (design: https://claude.ai/code/artifact/a76eb7fb-a3f6-4d35-a179-dbae5d1f6834).

## Screens and what changes
- **Risks** (`pages/RisksPage.tsx`):
  - The status chips become Row 1 views.
  - Row 2 holds Business service; the screen has no search today, so add one if the list supports it.
  - The result bar shows "N risks" with the Owned by me and Exception to a control switches.
  - The summary cards stay above.
- **Gaps** (`pages/GapsPage.tsx`):
  - The status chips become views.
  - Row 2: search plus Domain, Tier, Owner, Status (already multi-select).
  - The result bar holds the count and Owned by me.
- **Exceptions:**
  - Chips become views; Row 2 is Domain, Owner, Approver.
  - Export CSV stays in the page header.
- **Continuity:**
  - Row 2: the noun filter, Flag, Owner.
  - The result bar holds Only flagged.
- **Assessments queue** (`pages/AssessmentsQueuePage.tsx`):
  - Chips become views.
  - Row 2: search plus Domain, Framework, Tier, Maturity, Initiative, with More filters past about 5.
  - Owned by me and Excepted go in the result bar.
- **Compliance** (`pages/CompliancePage.tsx`):
  - The Period segmented control becomes Row 1.
  - Row 2 holds Measure, the framework level, and Tier.
- **Initiatives:** the My initiatives and Active only checkboxes become switches in the result bar.
- **Security Assurance Plan ▸ Schedule:**
  - The View segment (List | Timeline | Calendar) is a display choice: Row 1 if it's the only view group, otherwise at the display end of the result bar. Decide in the PR.
  - Row 2: search plus Type, Status, Owner.
  - The result bar holds Overdue only, Older done entries, Owned by me, and Show other Compass reviews.
  - **Coverage:** All / Has activity / No activity becomes Row 1.
- **Registers:**
  - The Registers list: the Archived checkbox becomes a switch.
  - **Entries** (`registers/EntriesTab.tsx`):
    - Row 2 holds one filter per field, behind More filters past about 5, plus "As at" as a date dropdown.
    - The checkboxes Incomplete, Archived and Only entries for <company> become switches.
    - Columns goes at the far right of the result bar.
    - **Export, Import and Add entry move to the page header.**
- **Risk assessments:** Row 2 holds Kind and Status, with the count in the result bar.
- **Actions** (`pages/ActionsPage.tsx`):
  - Chips become views.
  - My actions, Upcoming only, Overdue only and This company only go in the result bar.

## Notes
- Frontend only, unless a server-paged list needs to accept several values (then it joins the chain).
- Blocked by COM-2446.

## Done when
- On staging, every screen above uses the three rows, in light and dark.
- No chip row, checkbox or page action is left in a filter row.
- The screens' Vitest is updated and passes.