---
id: 01M9GC49EKZ32WBXP09WHKJ2ZS
created: 2026-12-10T16:21:06.131411Z
updated: 2026-12-10T17:22:45.76059Z
type: task
title: 'Inventory: a tab without a count (Settings) still sits half a pixel below the counted tabs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2513
sprint: sb9n123
comments:
- id: 01M9GFN5QDKNPEN2KN5FHVWX2F
  author: Steve Vine
  at: 2026-12-10T17:22:45.101768Z
  text: |-
    Pre-UAT on staging edb9fb675 (includes #2505, merged as 859392c1e; deployed by the sprint 140 session, browser smoke 48598679201 green), E2E Test Company, E2E Admin A, 10 Dec 17:18 GMT. PASSED.

    1. Desktop (1440 px), real build with nothing injected: all six Inventory tabs' text starts at 129.00 px. That's Technology assets 42, Devices 1568, Data assets 4, Software assets 19, Discovered 2/46 and Settings; before the fix Settings was at 129.50. Every pill is centred on its label (137.00 / 137.00), and the pill reports vertical-align: top. Screenshot: ~/compass-uat/sb9n123/COM-2513/desktop-tabs.png
    2. Phone: the visible tab is unchanged. Checking it turned up something else: "More", the menu the tabs fold into, sits 1 px below the visible tab. More isn't a tab and doesn't carry a tab's 2 px underline border. That predates this task and is fixed forward in COM-2514 (PR #2506, auto-merge on).
    3. The test passes (kit.test.tsx: the pill hangs from the top of the line; counted and uncounted labels share the 18 px line height).
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Found in COM-2508's pre-UAT on staging (2d51ac475), 10 Dec.** On desktop, every counted Inventory tab's text starts at the same height, but **Settings** (the one tab without a count) sits **0.5 px lower**. That is one device pixel on a Retina screen, which is the kind of offset Steve first noticed. COM-2508 point 3 asks for every tab to line up, with and without Settings.

Cause: the count pill uses smaller (11 px) text on the same baseline as the 13 px label. Both have an 18 px line height, but their baselines don't line up, so a counted tab's label line is 19 px tall and an uncounted one is 18 px. Centring those in the tab leaves a 0.5 px difference.

Fix, tried live on staging: give the pill `vertical-align: top`. Every tab's text then starts at the same pixel (129.00, Settings included), and each pill stays centred on its label (centres 137.00 / 137.00).

**Done when**
1. On desktop, every Inventory tab's text starts at the same height, with and without Settings, and the pills stay centred on their labels.
2. Phone unchanged.
3. A test keeps the pill aligned to the top of the label's line.

Independent, frontend only.