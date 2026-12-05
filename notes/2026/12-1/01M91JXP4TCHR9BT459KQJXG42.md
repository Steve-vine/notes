---
id: 01M91JXP4TCHR9BT459KQJXG42
created: 2026-12-04T22:31:13.306191Z
updated: 2026-12-05T00:20:09.867285Z
type: task
title: Every list that pages today uses the standard page bar
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2441
sprint: s5b5ggc
blocked_by:
- 01M91JWF348K745JQ1T9YENPDH
assignee: steve
label:
- improvement
priority: low
task_status: active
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