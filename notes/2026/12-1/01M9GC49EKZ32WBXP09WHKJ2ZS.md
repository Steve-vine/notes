---
id: 01M9GC49EKZ32WBXP09WHKJ2ZS
created: 2026-12-10T16:21:06.131411Z
updated: 2026-12-10T16:21:08.294556Z
type: task
title: 'Inventory: a tab without a count (Settings) still sits half a pixel below the counted tabs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2513
sprint: sb9n123
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Found in COM-2508's pre-UAT on staging (2d51ac475), 10 Dec.** On desktop, every counted Inventory tab's text starts at the same height, but **Settings** (the one tab without a count) sits **0.5 px lower**. That is one device pixel on a Retina screen, which is the kind of offset Steve first noticed. COM-2508 point 3 asks for every tab to line up, with and without Settings.

Cause: the count pill uses smaller (11 px) text on the same baseline as the 13 px label. Both have an 18 px line height, but their baselines don't line up, so a counted tab's label line is 19 px tall and an uncounted one is 18 px. Centring those in the tab leaves a 0.5 px difference.

Fix, tried live on staging: give the pill `vertical-align: top`. Every tab's text then starts at the same pixel (129.00, Settings included), and each pill stays centred on its label (centres 137.00 / 137.00).

**Done when**
1. On desktop, every Inventory tab's text starts at the same height, with and without Settings, and the pills stay centred on their labels.
2. Phone unchanged.
3. A test keeps the pill aligned to the top of the label's line.

Independent, frontend only.