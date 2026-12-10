---
id: 01M9GFFW6V539PFCMZZZPJX2RX
created: 2026-12-10T17:19:51.515524Z
updated: 2026-12-10T17:19:55.748788Z
type: task
title: 'Tab bar: on a phone, "More" sits a pixel below the visible tab'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2514
sprint: sb9n123
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Found in COM-2513's pre-UAT on staging (edb9fb675), 10 Dec.** At 390 px wide, Inventory shows one tab and the "More 5" menu. The "More" text and its count sit **1 px lower** than the tab's (text 181.09 against 180.16; pill centres 189.16 against 188.16). COM-2508 point 3 asks for all tabs to line up on phone too. This is in the shared tab bar, so it affects every page whose tabs fold into More.

Cause: every tab carries a 2 px bottom border (the underline marking the chosen tab), which lifts its content by 1 px. The More button has no border, and its padding is 10 px top and bottom.

Fix, tried live on staging: give More a transparent 2 px bottom border and 9 px padding top and bottom. The pills then sit at the same height (188.16 / 188.16), the text is within 0.07 px, and the bar's height is unchanged (40.14).

**Done when**
1. On a phone, "More" and its count line up with the visible tab, and the tab bar keeps its height.
2. Desktop unchanged (COM-2513).
3. A test keeps More's border and padding matched to a tab's.

Independent, frontend only.