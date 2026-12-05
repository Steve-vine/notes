---
id: 01M91JXP4TCHR9BT459KQJXG42
created: 2026-12-04T22:31:13.306191Z
updated: 2026-12-05T01:17:59.937593Z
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