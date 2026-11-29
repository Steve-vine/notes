---
id: 01M8M4NNYGH94ZX2VM4YNDBVMQ
created: 2026-11-29T17:12:03.28039Z
updated: 2026-11-29T17:12:12.55984Z
type: task
title: 'Workflows follow the menu''s pattern: "Add a block" opens a picker in the centre of the screen with Starts when / Check that / Then down the left and every block as a fixed-size tile three across, and New workflow''s starting points are the same tiles'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2287
sprint: sx39tkg
blocked_by:
- 01M8M4N5AZBSAHS1YG85BQP58J
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Independent** (screen only). Build after **COM-2286**, which makes the shared tile and writes the *Choosing from a list* convention. Steve, 29 Nov: the menu "will become the blueprint for other areas where items can be selected from a list such as the workflows screen".

**Awaiting Steve's call:** does the block list leave the side of the canvas for a centred picker (written below, my recommendation), or stay beside the canvas restyled as tiles one across?

## Why
Today the builder's **Blocks to add** sits in a narrow column beside the canvas: three headed lists (*Starts when*, *Check that*, *Then*) of bordered rows with a name and hint. **New workflow**'s *Start from* uses a third kind of card. Both are choices from a list, so both should look and behave like the menu.

## What people see
- **On the workflow canvas** (a new workflow, or editing one), an **Add a block** button replaces the column beside the canvas. The canvas gets that width back.
- **Add a block** opens a picker **in the centre of the screen**, like the menu:
  - *Starts when*, *Check that* and *Then* down the left, each with its count. It opens on *Then*, or on *Starts when* for a workflow with no trigger yet.
  - The blocks in that group as **fixed-size tiles, three across**: icon, name and the full plain-words description. A block that can't be added right now (e.g. a second trigger) says why on its tile rather than being hidden.
  - A **Find a block** box where the list is long.
- **Choosing a tile adds the block** as pressing one does today: after the selected block, joined to its first free path (a trigger replaces what starts it). The picker closes and the new block is selected. Esc or a click outside closes it without adding anything.
- **Dragging onto the canvas goes**; pressing a tile is the way to add. *(If Steve wants drag kept, the tiles can be dragged out of the picker onto the canvas.)*
- **New workflow ▸ Start from**: *Blank*, *Judge a check's evidence* and *A gap of its own* become the same tiles, three across, with an icon each.
- Only people who can manage workflows see Add a block, as today.

## Notes (technical)
- `workflows/builder/Palette.tsx` → a picker dialog built on COM-2286's `PickerTile` / `PickerGrid`. `WorkflowBuilder` gets the Add a block button and drops the palette column. `blocks.ts` gains an icon per entry.
- `pages/NewWorkflowPage.tsx` `START_OPTIONS`: `SimpleGrid` of `Paper` → `PickerGrid`.
- Check the builder and new-workflow tests, `AskPolarisPanel` (it may sit where the palette was), and e2e reaching blocks through `data-palette-entry` (keep it on the tiles).

**Done when:** on staging, as E2E Admin A in E2E Test Company, New workflow shows its three starting points as identical tiles. On the canvas, Add a block opens the picker in the middle of the screen with the three groups on the left and tiles three across. Choosing *Then ▸ Raise a gap* (or any action) adds it after the selected block, joined up, and the picker closes. Find a block narrows the tiles. The Browser smoke is green.