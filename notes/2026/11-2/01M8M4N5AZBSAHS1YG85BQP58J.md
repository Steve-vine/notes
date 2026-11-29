---
id: 01M8M4N5AZBSAHS1YG85BQP58J
created: 2026-11-29T17:11:46.271195Z
updated: 2026-11-29T21:19:06.003796Z
type: task
title: The Compass menu opens in the centre of the screen, and each group's pages are fixed-size tiles three across (icon, name, description, pin) with no group title over them; the tile layout becomes the pattern for choosing from a list
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2286
sprint: sx39tkg
comments:
- id: 01M8MC0BZ58HW7P8HYJT1CGEJQ
  author: Steve Vine
  at: 2026-11-29T19:20:13.54157Z
  text: |-
    Built: PR #2294, merged to main (ad11d264f). It goes to staging with the sprint's deploy.

    What people now see: the menu (Compass button or M) opens in the middle of the screen, about 1,010px wide. A group's pages are tiles of one size, three across: icon, name, the whole description, and the pin at the top right. The current page is tinted, and there's no group heading over the tiles. The menu keeps one height across groups. The pinned row holds eight tiles, and every one on the first row is numbered and answers 1–8. On a narrow screen the pinned row is three across and numbered 1–3, with page tiles two across (one on a phone).

    The tile is now a shared piece (the kit's PickerTile/PickerGrid), and the IA brief has a new "Choosing from a list" convention. ADR 0152 is amended for §2, §3 and §5.

    Differs from the task: nothing.
- id: 01M8MJT18KN4V8CAB5KQQDWH7G
  author: Steve Vine
  at: 2026-11-29T21:19:06.003646Z
  text: |-
    Pre-UAT: Passed (staging cca5f016d, E2E Admin A, E2E Test Company, 29 Nov). The Browser smoke line waits on COM-2293, the smoke's own walk.

    Steps and what I saw:
    1. Pressed M on the Dashboard. The menu opened in the middle of the screen, 1,010px wide.
    2. The pinned row held 8 tiles numbered 1–8, and "Vulnerabilities" fits on its tile.
    3. Playbook shows 5 identical 251×128 tiles (three, then two) with no heading over them.
    4. The menu's height stayed at 581px moving between groups.
    5. No description is cut off in any of the 10 groups.
    6. Arrow keys: Find a page ↓ to Playbook, → Frameworks, ↓ Content, → Decisions.
    7. Pinned Domains and Controls from their tiles. That made 10 pins: 1–8 on the first row, and the two new ones on a second row with no numbers.
    8. Pressed 8 and Inventory opened.
    9. Unpinned Domains and Controls again, so Admin A's pins are as they were.
    10. At 390px wide the menu fills the screen: pinned tiles three across numbered 1–3, groups above, page tiles one across.

    Screenshots: ~/compass-uat/sprint-135/COM-2286/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent** (screen only: no migration, no API change). Steve asked for it on 29 Nov as the first task of "UI - Consistency and Improvements". Amends ADR 0152 (the floating menu, COM-1744). The first screen to follow the pattern is the workflow builder (COM-2287).

## Why
The menu opens under the Compass button, and each group's pages are a two-column list of rows. Steve wants it in the middle of the screen, with every page as a tile of the same size and shape. This menu also becomes the pattern for other screens where you choose an item from a list.

## What people see
- **It opens in the centre of the screen**, across and down, over the dimmed page. The button or **M** opens it, and **M**, **Esc**, a click outside it or choosing a page closes it, as today.
- **It's bigger**: about 1,010px wide, enough for the groups down the left and **three tiles across** on the right, and for eight pinned pages in a row at today's size (below).
- **Each page is a tile**, and every tile has the same width and height whatever its text:
  - its icon at the top left and its pin at the top right;
  - its name;
  - its description underneath, all of it. Tiles are tall enough for the longest description today (three lines). A longer one added later ends in "…" and shows in full on hover.
  - The current page's tile is highlighted. The company's public Trust Centre tile has the new-tab arrow and no pin, as its row does today.
- **The title over the pages goes** (the small "PLAYBOOK" heading). The pane holds only the tiles; the highlighted group on the left already says which group you're in.
- **Pins work as today**: a tile's pin pins or unpins the page, and **P** pins the highlighted tile. A pinned tile shows its pin filled.
- **Keys**: the arrows move across and down the three-wide grid, ← from the left-hand tile goes back to the groups, and Enter opens the tile.
- **One height**: the menu stays the same height whichever group you look at (COM-1749). The tallest group (6 pages) is two rows of tiles.
- **Pinned pages: eight to a row, all of the first row numbered** (Steve, 29 Nov). The wider menu fits **eight** pinned tiles across at today's tile size (about 114px each; nine would need about 1,130px). Every tile on the **first row** shows its number and answers its key, **1–8**. Tiles on later rows have no number, as today. Dragging to reorder still works, and a page dragged onto the first row takes that place's number. On a narrow screen the pinned row is three across, and those three are numbered 1–3.
- **Unchanged**: Find a page, the groups list, and the foot (build on the left, the group's line on the right).
- **Narrow screens**: the menu fills the width, with the groups above the tiles, two tiles across where they fit and one on a phone.

**Assumption (my call):** Find a page's matches stay a ranked list with each match's group, because they're ordered by how well they match. Say if you want them as tiles too.

## The pattern for choosing from a list
- The tile and the grid of tiles are one shared piece, so the next screens use it rather than copying it.
- `brief/information-architecture.md` → *Screen conventions* gets **Choosing from a list**: the picker opens in the centre of the screen; groups down the left if there are any; fixed-size tiles three across (icon, name, full description, and a pin or other action at the top right); a Find box where the list is long; no title over the tiles.
- ADR 0152 gets an amendment dated 29 Nov recording the centred menu (§2), eight pins to a row numbered 1–8 (§3), and tiles in place of rows (§5).

## Notes (technical)
- `components/CompassMenu.tsx`: `Modal.Root` `styles.inner` anchors it top-left (ADR 0152 §6 comment). Centre it (justify/align center), keeping the narrow-screen fill. `MenuDialog` flex basis 760 → ~1010, so 8 pins at ≥114px: 8×114.3 + 7×8 gap + 32 padding + 2 border ≈ 1004.
- `menu.ts` `PINS_PER_ROW` 6 → 8. The number-key handler's `/^[1-6]$/` → derive it from the per-row count. Keep the number to the first row as drawn: on narrow, `i < 3`, and keys 1–3 only. The Kbd condition `i < PINS_PER_ROW` → `i < cols`.
- `Pages` / `PageRow` / `PageRowSpacer`: `cols` 2 → 3 (narrow 1–2). Drop `PaneTitle` from `Pages` and keep it for Matches. Draw rows as tiles with a fixed height, and keep the hidden spacer grid so the height stays fixed.
- Pull a `PickerTile` / `PickerGrid` into `components/kit` (with a kit test) and use it in the menu.
- Arrow-key navigation already uses `cols`; check ← from column 0 and ↑/↓ by 3.
- The Browser smoke (ADR 0135) and e2e helpers reach pages through `data-menu-page`. Keep those attributes, and run the menu tests (number keys 7 and 8 included) and `screen-conventions.test.ts`.

**Done when:** on staging, pressing M on any page opens the menu in the middle of the screen. Playbook shows its five pages as five identical tiles (three, then two), each with icon, name, full description and pin, and no "Playbook" heading over them. Moving between groups doesn't change the menu's height. Pinning from a tile adds it to the pinned row. With ten pages pinned, the first row holds eight tiles numbered 1–8, and pressing 7 or 8 opens that page; the other two sit on a second row without numbers, and "Vulnerabilities" fits on its tile. The arrows move across and down the tiles. At 390px wide the menu fills the screen with tiles one across. The Browser smoke is green.