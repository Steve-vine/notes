---
id: 01M91JXP4TCHR9BT459KQJXG42
created: 2026-12-04T22:31:13.306191Z
updated: 2026-12-05T02:47:19.093879Z
type: task
title: Every list that pages today uses the standard page bar
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2441
sprint: s5b5ggc
blocked_by:
- 01M91JWF348K745JQ1T9YENPDH
comments:
- id: 01M91WF0NSKJWD05KCEHREHMFJ
  author: Steve Vine
  at: 2026-12-05T01:17:58.329277Z
  text: |-
    Built and merged: PR #2440 (1a762fd52), 5 Dec 01:17 UTC. No migration, no API change.

    What people now see:
    - Every list that paged its own way has the standard page bar frozen at the bottom: Access Control ▸ Users, Groups, Devices, Directory roles, Shared mailboxes; Activity; Admin ▸ Event log and Files; Attestations ▸ Compliance by person; Audit ▸ Evidence ▸ Register, Archived and the Deletion log; a report's answer; an opened backup's records.
    - Lists inside a window or card use the same bar at their own foot (page kept with the window, not the address): a group's members (users, devices, contacts), Link existing evidence, a check's items (its page and its card on a control), a capture's items.
    - Activity and the Event log have no server total, so the bar reads "1–50 of more than 50" and offers one page past the one read; on the last page "51–70 of 70".
    - Access Control's old "Showing x of y" / page-size box is gone (the count is in the bar); sizes are 50 / 100 / 200 / 500 (300 and 400 gone). Counts above lists ("3 pieces of evidence", "12 archived", "N people"…) moved into the bar; Admin ▸ Files keeps "3.5 KB in all".
    - Each list still pages where it did (server, or browser for compliance by person).
    - Screen conventions: a new "one page bar" rule fails on Mantine Pagination or a hand-made Previous / Next anywhere but the bar, with a written "not-a-pager" escape (used for the plan calendar, plan timeline and review queue); the IA brief's "The page bar" section describes it.

    Notes and choices:
    - Lists whose server returns at most 200 offer 50 / 100 / 200; Activity and the Event log 50 / 100.
    - A group's members used to show 25 and a check's card 20; both now start at 50, the standard. Page sizes people had chosen on the five Access lists start again at 50 (stored under the old setting).
    - Admin ▸ Files keeps its page in the address under its own key so it can't clash with Backups'.
    - PageSizeControl retired. The bar gained two additive options (COM-2438's noun, this task's "more than" mode).

    Pre-UAT on staging after deploy: click through every list above, including the windows and cards; Activity and Event log read "of more than" and Next stops on the last page.
- id: 01M921JKSNV2ENDZSK0CN9KDD4
  author: Steve Vine
  at: 2026-12-05T02:47:19.093675Z
  text: |-
    Pre-UAT on staging 1a762fd52 (5 Dec): **Failed on one list (fix-forward COM-2442); Couldn't check a backup's records; everything else Passed.**
    Steps (E2E Admin A): Access Control Users, Groups, Devices, Directory roles, Shared mailboxes; group "All Active Employees" members window; Activity (Entity filters) and Event log; Admin ▸ Files (company filter) and Backups; Attestations ▸ Compliance by person (E2E, Test Company read only); Audit ▸ Evidence Register (Status filter), Archived, Deletion log; Access ▸ Reports ▸ "Inactive users" answer (not run); INS.10 ▸ Add evidence ▸ Link existing (cancelled); CHB-1 items on its page and its card on IDM.13; CHC-2's 6 Nov capture (210 items).
    Seen: Access lists' bar fixed at the bottom (Users 1,596; Groups 3,510; Devices 2,074; Directory roles 152; Shared mailboxes 268), Per page 50/100/200/500, search → page 1. Group members "1–50 of 990", page 20 "951–990" Next greyed, bar at the window's foot. Activity "1–50 of more than 50" … "2,001–2,050 of more than 2,050"; Entity Assessment ends "1,001–1,022 of 1,022" Next greyed. Event log "of more than …" then "301–315 of 315". Files "1–50 of 101", last "101–101 of 101", company filter "1–37 of 37". Attestations E2E "0 of 0", Test Company "1–2 of 2". Evidence Register "1–50 of 313", last "301–313 of 313", 200 remembered; Archived "1–10 of 10"; Deletion log "1–5 of 5". Link existing "1–50 of 184" at the window foot, filter from page 2 "1–8 of 8". CHB-1 "1–50 of 163" on its page and on its card. Capture "1–50 of 210", page 5 "201–210".
    Failed: a report's answer ("Inactive users", 193 rows: "1–50 of 193", paging works) has the bar below the last row, scrolling with the list, not frozen at the bottom of the screen like Users. Fix-forward COM-2442.
    Couldn't check: an opened backup's records (staging's only backups are Deleted; taking one is staging-wide). Steve: take a backup and open its records.
    Seen, outside this task: the Assessments screen's failing-items list under a check still shows 20 rows and "and 143 more — see all on Evidence Collection" (with an em dash); not one of the named lists.
    Screenshots: ~/compass-uat/sprint-136/COM-2441/ (access-report-answer-bar-not-frozen is the failure, plus 16 others).
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**From Steve, 4 Dec:** "freeze the feed screen one so this becomes a standard paging bar that can be used on all lists". Once the standard page bar exists, move every list that already pages onto it, so paging looks and behaves the same everywhere. This one is for consistency, not performance.

## Lists that page today, each its own way
- **Prev/Next with "a–b of N" in `ScreenFrame.Footer`:**
  - `access/UsersPage.tsx` (:44, :232-253; page size in localStorage :38);
  - `GroupsPage`, `DevicesPage`, `DirectoryRolesPage`, `SharedMailboxesPage` (these also use `PageSizeControl`);
  - `pages/ActivityPage.tsx:208`, `pages/EventLogPage.tsx:240`;
  - `attestations/AttestationsCompliance.tsx:507`.
- **Prev/Next not in a frame footer:**
  - `audit/EvidenceRegisterTab.tsx:199-209`, `audit/DeletionLogList.tsx:51-61`, `audit/ArchivedEvidenceTab.tsx:103`;
  - `admin/FilesSection.tsx:243`, `evidence/LinkExistingEvidence.tsx:188`;
  - `access/GroupDetailModal.tsx:175` (`MemberPager`).
- **Mantine `Pagination`:** `access/ReportDetailPage.tsx:390`, `admin/CopyCompare.tsx:511`, `checks/CheckItemsTable.tsx:100`, `collection/CaptureEvidence.tsx:95`.

## What people see
- **Every full-screen list above shows the standard page bar,** frozen at the bottom: the count, Previous / Next, page numbers, per page, the page in the address, and the person's page size remembered.
- **Lists inside a window or a card** (a group's members, linking existing evidence, a check's items, a capture) use the same bar, sitting at the foot of that window or card rather than the screen.
- **Each list's paging stays where it is now** (server or browser). Only the bar changes.
- `PageSizeControl` and the hand-made pagers are retired.

## Notes
- Add a screen-conventions test rule: no Mantine `Pagination` or hand-made Prev/Next outside the page bar. Update `brief/information-architecture.md` → Screen conventions.
- Blocked by the standard page bar task.

Independent: frontend only, no migration, no API change.

## Done when
- On staging, each list above pages with the standard bar.
- The conventions test catches a new hand-made pager.
- The existing Vitest for those screens is updated and passes.