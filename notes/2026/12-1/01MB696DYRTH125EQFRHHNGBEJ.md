---
id: 01MB696DYRTH125EQFRHHNGBEJ
created: 2026-12-31T14:48:49.880761Z
updated: 2026-12-31T18:30:34.622849Z
type: task
title: 'Inventory lists: columns other than the name don''t wrap (Technology, Code and images, Discovered)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2791
sprint: svc4rgm
comments:
- id: 01MB6NWETXMF5X8PPM3NNRJR4J
  author: Steve Vine
  at: 2026-12-31T18:30:34.589738Z
  text: |-
    Pre-UAT on staging 7a2c35a22, 31 Dec: PASSED.

    As E2E Admin A in E2E Test Company, every cell on Technology assets (45 rows), Data assets, Software assets, Devices, Code and images and Discovered was measured for text over more than one line. Only the Name (or Title) wraps, as intended; Location, Info, Business service and the rest stay on one line. No page or server errors.

    Not seen on real data: E2E Test Company has no Software entry that is In Inventory as several assets, nor any code or images. Automated tests cover those.

    Screenshots: ~/compass-uat/sprint-147/COM-2791/
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**Steve, 31 Dec 2026 (testing production, Inventory):** "The Location column is currently wrapping, can you make that non-wrapping." Then: "Check for any other wrapping columns." Then: "Check the other Inventory tabs for wrapping columns".

## What's wrong
A list cell stays on one line unless it is marked `data-wrap` (`index.css`), or draws its contents wrapped or stacked. Every tab checked in code, 31 Dec:

| Tab | Wraps | Stacks by design |
|---|---|---|
| Technology | Name, Location, Make, Model, Serial number, Info | |
| Code and images | Name, Business service | Owner ("Set by…" beneath), Business service (one per line) |
| Devices | Device | Device ("same device?" beneath) |
| Data | Name | |
| Software | Name | |
| Discovered | Name, In Inventory as, Reason | Name (summary and rule beneath), Suggested (up to three buttons) |

Overview and Settings have no such list.

## Fix
**These stop wrapping:**
- **Technology:** Location, Make, Model, Serial number, Info. Info's pills sit side by side (`InfoPills` in `AssetInfo.tsx`); check where else it is used before changing it there.
- **Code and images:** Business service. Each service stays on one line; several are still one per line.
- **Discovered (In Inventory view):** In Inventory as. Each asset stays on one line; several are one per line, not joined with commas. "Move…" stays beside its asset.

Each column widens to fit; nothing is cut short.

**These stay as they are (told to Steve):**
- The **name** column on every tab.
- **Discovered ▸ Reason** (Discarded view): it's a sentence someone typed.
- Everything that stacks by design.

## Done when
- On each tab, with every column ticked, a row is taller than one line only for its name, a Reason, or something that stacks by design. Use production's longest values.
- Every value is readable in full, and the table scrolls sideways if the window is too narrow.

Independent: frontend only. Goes well with COM-2788 (the Sources column), which frees up width. Not in a sprint yet (backlog, Steve).