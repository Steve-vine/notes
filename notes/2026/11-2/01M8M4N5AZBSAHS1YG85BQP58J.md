---
id: 01M8M4N5AZBSAHS1YG85BQP58J
created: 2026-11-29T17:11:46.271195Z
updated: 2026-11-29T17:11:50.447087Z
type: task
title: The Compass menu opens in the centre of the screen, and each group's pages are fixed-size tiles three across (icon, name, description, pin) with no group title over them; the tile layout becomes the pattern for choosing from a list
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2286
sprint: sx39tkg
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Independent** (screen only: no migration, no API change). Steve asked for it on 29 Nov as the first task of "UI - Consistency and Improvements". Amends ADR 0152 (the floating menu, COM-1744). The first screen to follow the pattern is the workflow builder (the next task in this sprint).

## Why
The menu opens under the Compass button, and each group's pages are a two-column list of rows. Steve wants it in the middle of the screen, with every page as a tile of the same size and shape. This menu also becomes the pattern for other screens where you choose an item from a list.

## What people see
- **It opens in the centre of the screen**, across and down, over the dimmed page. The button or **M** opens it, and **M**, **Esc**, a click outside it or choosing a page closes it, as today.
- **It's bigger**: about 1,000px wide, enough for the groups down the left and **three tiles across** on the right.
- **Each page is a tile**, and every tile has the same width and height whatever its text:
  - its icon at the top left and its pin at the top right;
  - its name;
  - its description underneath, all of it. Tiles are tall enough for the longest description today (three lines). A longer one added later ends in "…" and shows in full on hover.
  - The current page's tile is highlighted. The company's public Trust Centre tile has the new-tab arrow and no pin, as its row does today.
- **The title over the pages goes** (the small "PLAYBOOK" heading). The pane holds only the tiles; the highlighted group on the left already says which group you're in.
- **Pins work as today**: a tile's pin pins or unpins the page, and **P** pins the highlighted tile. A pinned tile shows its pin filled.
- **Keys**: the arrows move across and down the three-wide grid, ← from the left-hand tile goes back to the groups, and Enter opens the tile.
- **One height**: the menu stays the same height whichever group you look at (COM-1749). The tallest group (6 pages) is two rows of tiles.
- **Unchanged**: the pinned pages along the top (six to a row, drag to reorder, 1–6), Find a page, the groups list, and the foot (build on the left, the group's line on the right).
- **Narrow screens**: the menu fills the width, with the groups above the tiles, two tiles across where they fit and one on a phone.

**Assumption (my call):** Find a page's matches stay a ranked list with each match's group, because they're ordered by how well they match. Say if you want them as tiles too.

## The pattern for choosing from a list
- The tile and the grid of tiles are one shared piece, so the next screens use it rather than copying it.
- `brief/information-architecture.md` → *Screen conventions* gets **Choosing from a list**: the picker opens in the centre of the screen; groups down the left if there are any; fixed-size tiles three across (icon, name, full description, and a pin or other action at the top right); a Find box where the list is long; no title over the tiles.
- ADR 0152 gets an amendment dated 29 Nov recording the centred menu (§2) and tiles in place of rows (§5).

## Notes (technical)
- `components/CompassMenu.tsx`: `Modal.Root` `styles.inner` anchors it top-left (ADR 0152 §6 comment). Centre it (justify/align center), keeping the narrow-screen fill. `MenuDialog` flex basis 760 → ~1000.
- `Pages` / `PageRow` / `PageRowSpacer`: `cols` 2 → 3 (narrow 1–2). Drop `PaneTitle` from `Pages` and keep it for Matches. Draw rows as tiles with a fixed height, and keep the hidden spacer grid so the height stays fixed.
- Pull a `PickerTile` / `PickerGrid` into `components/kit` (with a kit test) and use it in the menu.
- Arrow-key navigation already uses `cols`; check ← from column 0 and ↑/↓ by 3.
- The Browser smoke (ADR 0135) and e2e helpers reach pages through `data-menu-page`. Keep those attributes, and run the menu tests and `screen-conventions.test.ts`.

**Done when:** on staging, pressing M on any page opens the menu in the middle of the screen. Playbook shows its five pages as five identical tiles (three, then two), each with icon, name, full description and pin, and no "Playbook" heading over them. Moving between groups doesn't change the menu's height. Pinning from a tile adds it to the pinned row. The arrows move across and down the tiles. At 390px wide the menu fills the screen with tiles one across. The Browser smoke is green.