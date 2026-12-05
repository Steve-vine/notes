---
id: 01M92QR069R3B7GACSFQR9JGG5
created: 2026-12-05T09:14:44.29777Z
updated: 2026-12-05T13:39:28.923601Z
type: task
title: Every remaining list, and the lists in windows and cards, use the standard filter bar
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2450
sprint: s5b5ggc
blocked_by:
- 01M92QP7VRMSKYS7HTRF3RCF99
comments:
- id: 01M932KX8NQQQQSJVS8P5GJM82
  author: Steve Vine
  at: 2026-12-05T12:24:44.565246Z
  text: |-
    Built and merged: PR #2451 (squash 850b3a4af). Frontend only, no migration. It includes the retirement step: the old quick-filter chips are gone, and the conventions test now fails any new hand-made filter area, search box or bulk bar.

    What people now see:
    - Playbook: Content has search plus Type, Kind, Status, Domain, Tested. Its bulk row (Generate PDFs, Export PDFs, Export as, Download, Delete) is the result bar's bulk bar. Its filters live in the address only (Back, the trail and shared links bring them back; no longer remembered for the session). Controls has search, Domain, Framework, with Show disabled as a switch. Domains and Frameworks have their switches in the result bar. Decisions has search and Status. The Library's type chips are views. A framework's Coverage tab "N selected" card is now the bulk bar.
    - Evidence and Audit: Evidence Register has five filters in row 2, with "Classify N…" in the bulk bar. Archived | Deletion log is row 1, and Include archived is a switch. Audits has Status, Kind, Framework, Year. On an audit, Import, Export and Add moved to the audit's own header, and Requests' selection uses the bulk bar. Link existing evidence is one row with More filters; its two Added date boxes became one Added dropdown.
    - Attestations: "Compliance by" is row 1; Only with overdue is a switch; Who reads what has Show and Reading group; Download CSV is in the page header.
    - Automation: Workflows and runs use filter buttons. Scripts' chips are views, with Unpublished changes a switch. Evidence Collection Overview's batch bar is the bulk bar, with More filters. Review's "What to review" is row 1. Server agent has Show archived as a switch, with New custom check in the page header.
    - Logs: Activity has Entity and Action with "<Company> only" as a switch. Event log has search, Type, About, Company and a When dropdown (Today, last 7/30/90 days) replacing the date boxes; old links with dates still work.
    - Integrations: Installed / All are views, with Kind / Category in row 2. Notifications: Unread only is a switch, kept in the address.
    - Locations and Business services have search and filters in row 2. Admin ▸ Files has Company and Attached to, kept in the address. The backup compare has views, with Put back… in the bulk bar.
    - Portal: Vendors has Department and Flag behind More filters. Actions' and Recertifications' chips and Requests' status are views. Search shows its count in the result bar.
    - Windows and record pages: an asset's Software tab support chips are views. The DDQ questions card and a contract review's clause assigning use the bulk bar. Add controls, the access request window and Connected assistants use the standard search.

    Decisions for Steve:
    - ChipLinks stays: the Compliance gauge's legend uses it to lead to a list, not to filter one.
    - Lists with no filter area are unchanged: group members, membership rules, a report's answer, the DSR disclosure window, Trust Centre questionnaires, check items, capture items, the deletion log.
    - Wording: bulk bars say "N selected" everywhere. Requests' bulk button reads "Change…" and clauses' reads "Assign…". A count with no total reads "1 document matches".
    - Link existing's Added filter is fixed choices (30 days, 90 days, 12 months, over 12 months): a custom from–to range can no longer be entered. Say if you need that back.
    - The Library's centred search stays as it was (a browsing page, not a table).

    Pre-UAT on staging: light/dark on every screen. Especially the audit header with tab actions beside status actions, the Event log's When, the Evidence Collection Overview bulk bar and Content's bulk bar.
- id: 01M936WRGV3Q5836SFQV4Z1022
  author: Steve Vine
  at: 2026-12-05T13:39:28.923287Z
  text: |-
    Pre-UAT on staging 850b3a4af (5 Dec, E2E Admin A, portal as E2E Asset Owner): PASSED apart from small defects logged as COM-2457.

    Passed:
    - Content: search, Type, Kind, Status, Domain (Tested once Type is Runbook). Bulk bar "2 selected · Generate PDFs (2) · Export as (2) · Delete (2) · Clear selection". The Delete window listed the two documents and was cancelled. Back and refresh keep the filters.
    - Audit header (AUD-1, Requests): Export · Import from spreadsheet · Add request · Move to Fieldwork · Edit · Cancel audit. At 1100 px the buttons wrap onto their own line without overlap. Requests' bulk bar opens "Change 2 requests" (cancelled). Findings has Import and Add a finding in the header.
    - Event log When: Any time, Today, last 7/30/90 days (?when=…), and refresh keeps it. An old link with since/until still filters to those days.
    - Evidence Collection Overview: "3 selected · Do something with them · Clear selection"; the menu offers Collect now, Switch off/on and Ask Polaris (closed). More filters (2) wraps at 1100 px.
    - Link existing evidence: one row with More filters (3) holding Framework, Control and Added. Added → In the last 30 days gives 185 pieces.
    - Evidence Register: five filters, and "Classify 2…" opens (cancelled). Archived | Deletion log is row 1.
    - Everything else matches the PR comment: Playbook, Audits, Attestations, Workflows and runs, Scripts, Review, Server agent, Activity, Integrations, Notifications, Locations, Business services, Search, the DDQ questions card. Back and refresh keep filters on every screen tried.
    - Portal: Vendors' More filters (2) for Department and Flag, kept in the address; My actions has type views and the switches.
    - Light and dark fine.

    Defects → COM-2457:
    - Admin ▸ Files: "Check files exist" is in the result bar.
    - An asset's Software tab: "Add software" is in the views row.
    - Event log: an old link's range reads as raw dates ("2026-12-01"), and the Event log has no result bar.
    - Evidence ▸ By framework: a line sits between the result bar and the table.
    - A 10–14 px gap between the result bar and the table on Scripts, workflow runs, an audit's Requests and Findings, Server agent and the DDQ questions card.
    - Content's search hint is clipped at 1100 px; Link existing's Added shows no Clear filters.

    Observations for Steve:
    - Two accent buttons side by side in the audit header (Add request, Move to Fieldwork).
    - Who reads what has both Download CSV and Export.
    - Evidence Register's page tick gives "50 selected" with no "Select all 315".
    - Content and Portal Vendors say "N … match" without "of N".

    Couldn't check: Portal Requests' and Recertifications' views (the portal test account has none). Steve should look with an account that has portal requests or recertifications.
    Screenshots: ~/compass-uat/sprint-136/COM-2450/ (131).
assignee: steve
label:
- improvement
priority: low
task_status: review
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