---
id: 01M92QR069R3B7GACSFQR9JGG5
created: 2026-12-05T09:14:44.29777Z
updated: 2026-12-05T11:13:15.728187Z
type: task
title: Every remaining list, and the lists in windows and cards, use the standard filter bar
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2450
sprint: s5b5ggc
blocked_by:
- 01M92QP7VRMSKYS7HTRF3RCF99
assignee: steve
label:
- improvement
priority: low
task_status: active
---
**From Steve, 5 Dec.** This is the last of the rollout of the standard filter bar from COM-2446. The design, the rules and Steve's four decisions are on COM-2446 (design: https://claude.ai/code/artifact/a76eb7fb-a3f6-4d35-a179-dbae5d1f6834). When it's done, no list in Compass should have a hand-made filter area.

## Full-screen lists
- **Playbook:**
  - **Content** (`pages/ContentPage.tsx`):
    - Row 2: search plus Type, Kind, Status, Domain, Tested.
    - The bulk row (Generate PDFs, Export PDFs, Export as, Download, Delete) becomes the result bar's bulk bar.
    - Its own URL and localStorage handling moves to the shared address hooks.
  - Controls: search plus Domain and Framework; Show disabled in the result bar; Export stays in the page header.
  - Domains and Frameworks: their switches move to the result bar.
  - Decisions: search plus Status.
- **Evidence and Audit:**
  - Evidence Register:
    - Row 2: Where it came from, Evidence type, Status, Compliance, Classification.
    - "Classify N…" moves into the result bar as its bulk bar.
  - Archived: Archived | Deletion log becomes Row 1.
  - By control and By framework: filters in Row 2, the count in the result bar.
  - The Audit Evidence page: Include archived becomes a switch.
  - Audits: Status, Kind, Framework, Year.
  - An audit's Findings and Requests tabs: their filters go in Row 2; "Import from spreadsheet" and Export move to the page header (the audit's own header); Requests' selection uses the result bar's bulk bar.
- **Attestations:**
  - Open: Only with overdue in the result bar.
  - Compliance: "Compliance by" (group / content / person) becomes Row 1; its switches go in the result bar.
  - Who reads what: Show and Reading group in Row 2.
  - Export stays in the page header.
- **Automation:**
  - Workflows (Status, Trigger) and a workflow's runs (Outcome).
  - Scripts: chips become views; Unpublished changes becomes a switch.
  - **Evidence Collection:**
    - All checks: filters in Row 2.
    - Coverage: the summary cards stay above; its `BatchBar` becomes the result bar's bulk bar; More filters past about 5.
    - Review: "What to review" becomes Row 1.
    - Server agent: Show archived goes in the result bar.
- **Logs:**
  - Activity: Entity and Action; "<Company> only" in the result bar.
  - Event log: search plus Type, About, Company; Export moves to the page header.
- **Integrations:** chips become views; Kind and Category go in Row 2.
- **Notifications:** Unread only goes in the result bar; its filter moves into the address.
- **Locations and Business services:** search and filters in Row 2.
- **Admin ▸ Files:** Company and Attached to in Row 2.
- **Portal:**
  - Vendors and Actions follow their internal equivalents.
  - Actions' chips become views.
- **Search:** the count goes in the result bar.

## Lists inside a window, a card or a record's page (decision 4: same controls, fewer rows)
- group members (`access/GroupDetailModal.tsx`)
- link existing evidence (`evidence/LinkExistingEvidence.tsx`)
- check items (`checks/CheckItemsTable.tsx`)
- capture items (`collection/CaptureEvidence.tsx`)
- the deletion log (`audit/DeletionLogList.tsx`)
- the backup compare (`admin/CopyCompare.tsx`)
- the DDQ questions card
- membership rules (`access/MembershipRulesSection.tsx`)
- an integration's action panel
- the Add evidence window
- the DSR disclosure window
- Trust Centre portal questionnaires
- a report's answer (`access/ReportDetailPage.tsx`)
- an asset's Software tab (`inventory/SoftwareTab.tsx`, whose chips become views)

Each uses the same search, dropdown and switch look. It skips the rows it doesn't need: often no views, and the result bar only when there are switches or a selection.

## Notes
- Once every screen is moved, retire whatever the kit no longer needs: `QuickChips`, `ChipLinks`, and the hand-made bulk bars.
- Tighten the conventions test so a new hand-made filter area fails.
- Frontend only, unless a server-paged list needs to accept several values (then it joins the chain).
- Blocked by COM-2446.

## Done when
- On staging, every screen above uses the standard bar, in light and dark.
- A search of the code finds no `QuickChips`, no checkbox or switch in a filter row outside the result bar, and no page action inside a filter bar.
- The conventions test enforces it.
- The screens' Vitest is updated and passes.