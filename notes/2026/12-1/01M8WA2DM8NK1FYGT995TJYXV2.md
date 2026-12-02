---
id: 01M8WA2DM8NK1FYGT995TJYXV2
created: 2026-12-02T21:20:19.080456Z
updated: 2026-12-02T21:21:25.710184Z
type: task
title: 'Asset page layout (1 of 7): the asset pages take the Vendor page''s tabbed layout — header facts and ⋯ menu, fact cards, URL-backed tabs — plus a new shared Needs attention card'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2374
sprint: s5b5ggc
assignee: steve
label:
- feature
priority: medium
task_status: backlog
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