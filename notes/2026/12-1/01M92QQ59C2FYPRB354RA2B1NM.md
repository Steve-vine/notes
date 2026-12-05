---
id: 01M92QQ59C2FYPRB354RA2B1NM
created: 2026-12-05T09:14:16.748062Z
updated: 2026-12-05T10:38:21.367818Z
type: task
title: Posture lists use the standard filter bar
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2448
sprint: s5b5ggc
blocked_by:
- 01M92QP7VRMSKYS7HTRF3RCF99
assignee: steve
label:
- improvement
priority: medium
task_status: active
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