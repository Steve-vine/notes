---
id: 01M8M4NNYGH94ZX2VM4YNDBVMQ
created: 2026-11-29T17:12:03.28039Z
updated: 2026-11-29T21:19:21.303815Z
type: task
title: The workflow canvas fills the window below the tabs; + Add at its top left opens a block picker like the menu (Triggers / Conditions / Actions down the left, tiles three across); a block's settings float over the canvas; a blank workflow starts with nothing on it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2287
sprint: sx39tkg
blocked_by:
- 01M8M4N5AZBSAHS1YG85BQP58J
- 01M8M6G9YMVY792GNPQDWE7KM0
comments:
- id: 01M8MDXAZPNCWAVRPFFG8Q6F0G
  author: Steve Vine
  at: 2026-11-29T19:53:31.382004Z
  text: |-
    Built: PR #2298, merged to main (7cb318250). It goes to staging with the sprint's deploy.

    What people now see:
    - On the Workflow tab, the canvas (or the sentences) runs from under the tabs to the bottom of the window. The column of blocks beside it is gone.
    - "+ Add" floats at the canvas's top left, with the hover "Add a block (A)". It and the A key open the block picker in the middle of the screen, laid out like the menu:
      - Find a block along the top;
      - Triggers, Conditions and Actions down the left (renamed from Starts when, Check that and Then), each with its count;
      - the group's blocks as tiles three across, with icon, name and full description.
    - The picker opens on Triggers while nothing starts the workflow, otherwise on Actions. A block that doesn't go with the trigger says why on its tile.
    - Choosing a tile adds the block after the selected one, closes the picker and opens the new block's settings. Pressing A again (while Find is empty), Esc or a click outside closes it. A does nothing while typing in a field or under another window.
    - A block's settings and Ask Polaris float over the right of the canvas. The canvas never resizes; it pans a selected block out from under the panel. Esc closes the settings.
    - Blank starts with an empty canvas and no trigger box. It can be saved before a trigger is chosen, but not enabled (Enable's hover says why).
    - Boxes and their settings say Trigger / Condition / Action. The sentences still read as sentences.

    Differs from the task: A closes the picker only while Find a block is empty, the same as M with the menu. With text in Find, "a" types a letter.
- id: 01M8MJTG6QFW4V3XXTGMZSF2CH
  author: Steve Vine
  at: 2026-11-29T21:19:21.303603Z
  text: |-
    Pre-UAT: Passed, with one follow-up fixed in COM-2294 (staging cca5f016d, E2E Admin A and Viewer, E2E Test Company, 29 Nov).

    Steps and what I saw:
    1. New workflow ▸ Blank (named) opened an empty canvas with no boxes. The canvas fills the window below the tabs (to 16px from the bottom) with + Add at its top left.
    2. A opened the picker in the middle of the screen on Triggers: Triggers 8 / Conditions 11 / Actions 5 down the left, tiles three across with icons and full descriptions, and the cursor in Find a block. Pressing A again closed it.
    3. + Add ▸ Evidence collected put the trigger on the canvas.
    4. + Add ▸ Conditions ▸ The evidence's status joined the condition below the trigger. Its settings floated over the right of the canvas, and the canvas didn't resize.
    5. With an Evidence collected trigger, Run script is greyed: "Doesn't go with 'Evidence collected'".
    6. As Viewer: no + Add, and A does nothing.

    Found and logged as COM-2294: on WFL-3, with nothing selected and the trigger's point already joined, an added block was placed below everything and partly off the canvas. COM-2294 now brings a new block into view.

    Screenshots: ~/compass-uat/sprint-135/COM-2287/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent** (screen only: the server already keeps a workflow with nothing to start it, as a problem that blocks enabling but not saving). Build after **COM-2286** (the shared tile and the *Choosing from a list* convention). COM-2288 (the page's header) touches the same builder file; build this after it, since 2288 moves Canvas/Sentences and Ask Polaris out of the row this task removes, and takes away the "things to put right" banner. Pinned blocks along the top of the picker are **COM-2290** (on the chain: they're saved with the person).

Steve, 29 Nov: with the space freed up, the column of blocks down the left goes in favour of a picker like the menu; the canvas takes the whole window; an add button on the canvas opens the picker, and so does the **A** key; a block's settings float rather than squeezing the canvas; and Blank starts blank.

## What people see
**The canvas fills the window**
- On the Workflow tab, the canvas (or the Sentences view) runs **from under the tabs to the bottom of the window, edge to edge** of the page's content area. The column of blocks on the left goes, and nothing sits beside it.
- The page itself doesn't scroll on the Workflow tab; the canvas pans and zooms as today. In a very short window the canvas keeps a sensible minimum height and the page scrolls.

**+ Add, at the canvas's top left, or the A key**
- A **+ Add** button floats in the canvas's top-left corner, over the canvas, for anyone who can manage workflows. Viewers don't see it. Its hover says "Add a block (A)".
- **Pressing A** opens the picker too (Steve, 29 Nov), the way **M** opens the menu:
  - It works anywhere on a workflow's page or New workflow while the canvas or the Sentences view is showing, for someone who can manage workflows.
  - It does nothing while you're typing in a field (a block's settings, Ask Polaris, Find a block), or while another window is open (the menu, Edit details, Test, Enable).
  - Pressing **A** again, or **Esc**, closes the picker. **(My call:** A toggles it, as M does the menu.)
  - It does nothing on the Runs and Versions tabs, and on a phone, where blocks aren't added.
- Either way, it opens the **block picker** in the centre of the screen, like the menu (COM-2286):
  - **Triggers**, **Conditions** and **Actions** down the left (renamed from *Starts when*, *Check that* and *Then*), each with its count. It opens on **Triggers** when the workflow has no trigger yet, otherwise on **Actions**.
  - That group's blocks as **fixed-size tiles, three across**: icon, name and the full plain-words description. A block that can't go with this workflow's trigger says why on its tile rather than being hidden.
  - **Find a block** above the groups searches every block by name and description. The cursor starts there, so typing straight after A searches.
  - The pinned blocks along the top come with COM-2290.
- **Choosing a tile adds the block**, as pressing one in the column does today: after the selected block, joined to its first free path (COM-2292 lets you choose which). A trigger replaces what starts it, or becomes the first box on a blank canvas. The picker closes and the new block is selected, with its settings open.
- **Esc**, a click outside, **+ Add** or **A** again closes it without adding anything. Arrow keys move through groups and tiles and Enter adds, as in the menu.
- Dragging blocks from a column onto the canvas goes with the column. Blocks already on the canvas are still dragged around it as today.

**Settings float over the canvas**
- Clicking a box opens its settings in a **panel floating over the right of the canvas**, with a shadow and a ✕. The canvas **doesn't shrink or move** when it opens or closes.
- If the box you clicked would sit under the panel, the canvas pans just enough to keep it in view.
- **Ask Polaris** opens the same way, floating over the right of the canvas. If both are open, the box's settings sit above Polaris and each scrolls on its own. **(My call:** they behave alike.)
- Clicking empty canvas or ✕ closes the settings; Esc does too.

**A blank workflow is blank**
- **Start from ▸ Blank** opens an **empty canvas**, with no trigger box. **+ Add** (or **A**) is the way in, opening on Triggers.
- Until it has a trigger, **Enable is greyed out** and its hover says "Before enabling it: choose what starts it" (COM-2288 lists problems there; there's no banner). It **can still be saved**, kept as "nothing starts it yet" as the Workflows list already says, but not enabled.
- *Judge a check's evidence* and *A gap of its own* start with their blocks drawn, as today.

**Wording**: the picker's groups and a block's labels say **Trigger**, **Condition** and **Action** ("Add action: Raise a gap"). The sentences view still reads as sentences ("When evidence is collected… check that… then…").

**Phone**: unchanged: sentences only, blocks added on a wider screen.

## Notes (technical)
- `WorkflowBuilder.tsx`: drop the `220px` palette column and the `360px` side column from the grid. The canvas `Paper` becomes `position: relative`, height `calc(100dvh - <top of canvas>)` (measure with a ref / ResizeObserver rather than the fixed `100vh - 330px`), min ~480px.
- **A**: `useHotkeys([['a', toggle]])` in the builder while `canEdit && !phone` (the page mounts the builder only on the Workflow tab, since `keepMounted={false}`). Mantine's hotkeys already ignore inputs, textareas and contenteditable. Guard with the menu's `anotherDialogOpen()` (move it from `CompassMenu.tsx` into a shared helper) so A does nothing over another dialog. Inside the open picker, handle `a`/`A` in its own keydown, ignoring it once Find a block has text, and close.
- `StepPanel` / `AskPolarisPanel`: absolutely positioned over the canvas (right 12px, top 12px, width 360, max-height 100% − 24px, own ScrollArea, `shadow="md"`). Canvas pan-into-view: offset by the panel's width when the selected node's rect intersects it.
- `Palette.tsx` → `BlockPicker` (Modal, centred) on `PickerTile` / `PickerGrid`; `GROUP_WORDS` → `{ trigger: 'Triggers', condition: 'Conditions', action: 'Actions' }` for the picker, with singulars for aria labels. `blocks.ts` gains an icon per entry (and the catalogue's entries a fallback icon per group).
- `model.ts` `blankDefinition()` → `trigger: { kind: null, next: null }`, with no `trigger` in `layout`. `Canvas` draws no trigger node while `kind === null`; adding a trigger entry sets the kind and places the node top-centre. The definition problems already flag a missing trigger (`definition.py` reads a null trigger), so check its wording reads well in Enable's hover. `WorkflowTestDrawer` gets `triggerKind` null, so Test says "Choose what starts it first".
- Keep `data-palette-entry` on the tiles for e2e. Builder tests (A opens, A closes, A ignored in a field and over another dialog), canvas tests, new-workflow tests, `screen-conventions.test.ts`.

**Done when:** on staging, as E2E Admin A in E2E Test Company:
- New workflow ▸ Blank opens an empty canvas filling the window below the tabs, with + Add at its top left.
- Pressing **A** opens the picker in the middle of the screen on Triggers, with Triggers / Conditions / Actions down the left, tiles three across, and the cursor in Find a block. Pressing **A** again closes it.
- Choosing *Evidence collected* puts the trigger on the canvas with its settings floating on the right, and the canvas doesn't resize.
- Typing "a" in a block's settings types a letter and doesn't open the picker.
- + Add ▸ Actions ▸ *Raise a gap* adds it joined below. Find a block narrows the tiles.
- Saving with no trigger is allowed, and Enable's hover says to choose what starts it.
- The Browser smoke is green.