---
id: 01M8WA2DM8NK1FYGT995TJYXV2
created: 2026-12-02T21:20:19.080456Z
updated: 2026-12-03T02:36:25.576504Z
type: task
title: 'Asset page layout (1 of 7): the asset pages take the Vendor page''s tabbed layout — header facts and ⋯ menu, fact cards, URL-backed tabs — plus a new shared Needs attention card'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2374
sprint: s5b5ggc
comments:
- id: 01M8WDCZ98ZV848GG5AWRAN87W
  author: Steve Vine
  at: 2026-12-02T22:18:30.568821Z
  text: |-
    Merged: PR #2378 (baf7bc48e), 2 Dec 22:17. Screen only, no migration.

    What people now see
    - The Technology, Data and Software asset pages take the Vendor page's layout: header, facts row, then tabs. Overview holds today's cards for now (tasks 2–7 move them into their tabs); History holds the audit trail, for people who can read the activity log. The chosen tab is in the address (?tab=history); a tab you can't see lands on Overview.
    - A ⋯ menu in the header holds the lifecycle moves that were buttons on the Lifecycle card: Mark live / offline / deprecated / cold storage, Decommission…, Reopen…, Delete…, Delete as a duplicate…. Only people who can edit the register see it, and it offers only the moves allowed (decommissioned: Reopen and Delete; Software: Delete only).
    - Delete's window now lists what's in the way, each with Remove; Delete stays off until nothing is left.
    - Status moved from a fact card to a dot in the header (Technology and Data).
    - New Needs attention card at the top of Overview with the rows every asset shares: "Never confirmed accurate" / "Review overdue since…" (Confirm), "The owner, X, has left" (Change owner). Readers see the rows without buttons; hidden when there's nothing to fix.
    - Screen conventions gain "An asset page". The owner portal's pages are unchanged.

    For Steve to check
    - "Never confirmed accurate" will show on many assets: correct, but judge whether it's too noisy.
    - Look at an asset page and /dev/kit in light and dark (colours are the theme's own; a test bans fixed colours).

    Survey of every card on today's three pages, with the task that places it: kept for tasks 2–7.
- id: 01M8WW57K8TZYKWVS77KVQYQ6P
  author: Steve Vine
  at: 2026-12-03T02:36:25.576327Z
  text: |-
    Pre-UAT: **Passed** (staging 89428eb1b, E2E Test Company, as E2E Admin A; light and dark).

    - Technology asset pages take the new layout: ref, kind and status dot in the header; facts row; tabs kept in the address (?tab=…); a tab you can't see lands on Overview.
    - ⋯ menu (Admin A): on a live asset it offers Mark offline, Mark deprecated, Decommission…, Delete… (and Delete as a duplicate… when something is in the way). On a decommissioned one it offers only Reopen…, Delete…, Delete as a duplicate….
    - Delete… on my test asset (AST-74) with an access entry, a service, a risk and a decision linked: the window listed each under "In the way" with Remove, and Delete stayed off. On AST-71, with nothing in the way, Delete was on. I cancelled both.
    - Decommission… and Reopen… (with a reason and "Goes back to") work from the menu. The reopening shows in Lifecycle with its reason.
    - Needs attention card is at the top of Overview, with its TO DO / HIGH / FAIL / COULDN'T TELL rows and one action each. It's hidden on a decommissioned asset. It looks right in light and dark.
    - Never confirmed accurate → Confirm works: the row goes and Last verified fills in.
    - I only checked the Technology page here. The Data and Software pages belong to COM-2379 / COM-2380.
    - Couldn't check the reader's view (rows without buttons, no ⋯): none of the E2E test accounts except the admins can open Inventory on the internal pages. Viewer, Analyst and Access Manager all get "You need permission to view the inventory".
    - For Steve (noted, not a defect): "Never confirmed accurate" shows on almost every E2E asset.

    Screenshots: ~/compass-uat/sprint-136/COM-2374/ (also see COM-2375).
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Parent of the asset page redesign.** Steve's design is at https://claude.ai/artifact/YJuP5eQ7Guu7EtjqGoHr3m (reviewed 2 Dec). The other tasks in the series build on this one. It's **independent**: screen only, unless the Needs attention list turns out to need data the pages don't load (decide when planned). The series is stacked, because every task edits the same three pages.

## What's there today
- All three asset pages (Technology `ContainerDetailPage`, Data `DataAssetDetailPage`, Software `SoftwareAssetDetailPage`) use the kit: `DetailHeader`, `SummaryCards`, `DetailColumns`.
- None of them uses tabs. Each is one long run of cards, with Lifecycle and Owners in the side column.
- Things needing attention are scattered across the page as badges and banners. There's no single summary.

## What Steve wants
**One layout for all three pages, copying VendorDetailPage's pattern**, which already has the pieces:
- **Header:** `DetailHeader` with a ref badge, the kind, and a status dot.
  - The line under the title gives the kind and form (e.g. "System · Windows server · Virtual").
  - Actions on the right: **Confirm accurate**, **Edit**, any page-specific primary action (Start a risk assessment when critical; Read now, COM-2372), then a **⋯ menu**.
  - The ⋯ menu holds the lifecycle moves (mark live / offline / deprecated / cold storage, Decommission, Reopen, Delete, Delete as a duplicate), like `VendorMenu`. Their guards and modals are unchanged, including Delete's "in the way" list.
- **Fact cards:** `SummaryCards` row of up to 7 key facts per page. Pills (criticality, classification, vulnerabilities, support) use the existing pills and never truncate. **A fact shown here isn't repeated in a card below.**
- **Tabs:** `TabBar` plus `useTabParam`, so the tab is in the URL.
  - Each tab can show a count. Tabs that don't fit fold into More.
  - **A tab with nothing that applies to the asset is hidden**, not shown empty.
  - Overview holds `DetailColumns`, with a main column and a sticky side column that drops below on a narrow screen.
- **Needs attention card (new, shared)** at the top of Overview's main column:
  - One row per thing to fix. Each row has a tag pill (HIGH / CRITICAL / FAIL / COULDN'T TELL / TO DO / WAITING), one line saying what's wrong, and **one action** that does it or goes to the right tab.
  - It **gathers the signals that are scattered today**: needs-completing, Waiting values (Update / Discard), overdue review, owner has left, failing checks, open vulnerabilities, reassess due, not screened, and so on.
  - It **replaces the empty "None / nothing linked" cards**. A card with nothing in it is no longer shown on its own; its gap becomes a TO DO row here, if it's a gap at all.
  - Hidden when there's nothing to fix.
  - **No dimmed line under its title** ("a screen does not explain itself"). Each page's task lists its rows.
- **Light and dark:** use Compass's theme and adaptive colours, not the design's fixed dark colours.
- Works on a 13–14" laptop: fact cards wrap, tabs fold into More, the side column drops under.

## Keep working
- The owner portal's pages (`PortalContainerPage`, `PortalDataAssetPage`, `PortalSoftwareAssetPage`) reuse cards these pages export (`RecordCard`, `HostingResilienceCard`, `RecertReviewsCard`, `LifecycleCard`, `PortalAssetVulnerabilitiesCard`). Moving the cards mustn't break the portal. The portal keeps its own layout.
- Every permission rule on every card and action stays as it is.

## Also
- `brief/information-architecture.md` → Screen conventions: add "An asset page". It covers the tabbed layout, the ⋯ menu for lifecycle moves, "a fact is shown once", and the Needs attention rule (gaps become rows, not empty cards).

## Done when
- The Needs attention card exists as a shared kit piece, with its row types, in light and dark.
- The three pages use it as each page's task describes.
- The convention is written up, and the screen-conventions test and the Browser smoke pass.