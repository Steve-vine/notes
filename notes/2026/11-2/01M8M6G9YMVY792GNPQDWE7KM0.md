---
id: 01M8M6G9YMVY792GNPQDWE7KM0
created: 2026-11-29T17:44:04.308222Z
updated: 2026-11-29T17:44:14.507636Z
type: task
title: 'A workflow''s page header is one line shorter: a version pill (V2) after the name, Canvas/Sentences and Ask Polaris up beside Save, Test and Enable, a Rename button instead of the Name box, and New workflow asks for the name first'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2288
sprint: sx39tkg
blocked_by:
- 01M8M4N5AZBSAHS1YG85BQP58J
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
**Independent** (screen only: the API already saves a name and description with each version). Steve asked for it on 29 Nov. Uses COM-2286's shared tile for New workflow's starting points (moved here from COM-2287). COM-2287 (the block picker) touches the same builder file, so whichever merges second rebases.

## Why
A workflow's page spends a line under its name on "Version 2 · changed by … on …", which the Versions tab already says. The Canvas/Sentences switch, Ask Polaris and the Name box sit in a row of their own over the canvas. WFL-2 shows a description ("E2E test: no more than ten directory-role assignments grant Global Administrator.") that nobody can set on screen: only Polaris and the API can write one.

## What people see
**The header**
- **A version pill after the name**: "WFL-2 · Enabled" above, then *Global admins capped* **V2**. The pill says only the version, with no who or when (those stay on the Versions tab).
- **The line under the name goes.** "Version … changed by … on …" is gone, and the rest of the page moves up a line. Two things that sat on it move:
  - **Unsaved changes** becomes an orange pill after the version pill (**V2** **Unsaved changes**), shown only while there are some.
  - **Enabled by … on …** moves to the hover on the *Enabled* status dot.
- **Top right, in this order:** **[Canvas | Sentences]**, **Ask Polaris**, then **Rename**, **Discard changes** (only while there are unsaved changes), **Save**, **Test**, **Enable/Disable**. Canvas/Sentences and Ask Polaris show only on the Workflow tab; Runs and Versions show the rest. People who can't manage workflows see Canvas/Sentences and Test, as today (no Ask Polaris, Rename, Save or Enable).
- **The row over the canvas goes**: the canvas starts straight under the tabs (and the description, if there is one).

**Rename**
- **Rename** opens a small window: **Name** (required) and **What it's for** (optional, a sentence or two). This is the description, so it can now be set and changed on screen.
- **Rename saves at once** as a new version with the new name and description, and the title and pill update (V2 → V3). Unsaved changes on the canvas stay unsaved and are untouched. An empty name can't be saved ("Give it a name").
- The description shows where it does today, at the top of the Workflow tab, and in a version's window on the Versions tab.

**New workflow asks for the name first**
- **New workflow** opens with **Name** (required) and **What it's for** (optional) at the top, then **Start from** as three tiles (*Blank*, *Judge a check's evidence*, *A gap of its own*), the same fixed-size tiles as the menu (COM-2286) with an icon each.
- Choosing a tile without a name asks for it ("Name it to start") and goes no further. With a name it opens the canvas with the name as the page title and the same header as above (Canvas/Sentences, Ask Polaris, Rename, Cancel, Test, Save).
- Nothing is kept until it's saved, as today (ADR 0155 §6). Saving makes version 1, disabled.
- So "Name it to save it" on the canvas (COM-1861) no longer arises; leaving with unsaved changes still asks first.

**Phone**: the header wraps as today. The canvas is sentences-only on a phone, so there's no switch, and Rename is in the header like everything else.

## Notes (technical)
- `pages/WorkflowPage.tsx` `WorkflowHeader`: the title becomes `<>{name} <Pill>V{current_version}</Pill></>` using the kit pill (screen conventions: a pill never truncates). Drop the Version `facts`. "Unsaved changes" → pill; "Enabled by" → a `Tooltip` on the `StatusDot` meta. Pass `facts` only if something remains (nothing does).
- Move `SegmentedControl` + Ask Polaris out of `WorkflowBuilder` into header actions: lift `view` and `askOpen` to the page (props or a small context), shown when `tab === 'workflow'`. The same goes for `NewWorkflowPage`.
- Rename modal: `save.mutateAsync({ name, description, definition: saved.definition })` (the saved definition, not the draft), then patch `edit` so its name and description follow. `useNameToSave` / `NameNeeded` and the builder's `nameRef`/`nameError` go once the name is always set; keep the server's empty-name refusal.
- `NewWorkflowPage`: name + description fields above a `PickerGrid` of `START_OPTIONS`.
- Tests: `WorkflowPage`, `NewWorkflowPage`, builder tests, the e2e workflow journeys (they fill the Name box today), `screen-conventions.test.ts`.

**Done when:** on staging, as E2E Admin A in E2E Test Company, WFL-2's page shows *its name* **V2** with no line under the title, and Canvas/Sentences, Ask Polaris, Rename, Save, Test and Disable along the top right. Changing a block shows the Unsaved changes pill. Rename to a new name with a "What it's for" sentence saves at once as V3 with the new title and description at the top of the tab, and the canvas change is still unsaved. New workflow refuses a starting tile until it has a name, then opens the canvas titled with that name, and Save makes version 1. The Browser smoke is green.