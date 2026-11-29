---
id: 01M8M6G9YMVY792GNPQDWE7KM0
created: 2026-11-29T17:44:04.308222Z
updated: 2026-11-29T19:20:18.994982Z
type: task
title: 'A workflow''s page header is one line shorter: a version pill (V2) after the name, Canvas/Sentences and Ask Polaris up beside Save, Test and Enable, an Edit details button instead of the Name box, New workflow asks for the name first, and the Workflows list shows each one''s description in place of Starts when'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2288
sprint: sx39tkg
blocked_by:
- 01M8M4N5AZBSAHS1YG85BQP58J
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent** (screen only: the API already saves a name and description with each version, and the Workflows list already receives each one's description). Steve asked for it on 29 Nov. Uses COM-2286's shared tile for New workflow's starting points (moved here from COM-2287). Build before COM-2287 (the block picker and full-window canvas), which works in the same builder file.

## Why
A workflow's page spends a line under its name on "Version 2 · changed by … on …", which the Versions tab already says. The Canvas/Sentences switch, Ask Polaris and the Name box sit in a row of their own over the canvas, and a red banner ("2 things to put right before it can be enabled — marked on the blocks. It can still be saved.") sits under them. WFL-2 shows a description ("E2E test: no more than ten directory-role assignments grant Global Administrator.") that nobody can set on screen: only Polaris and the API can write one. Steve, 29 Nov: the description belongs on the Workflows list, not on the workflow's page, and the banner goes.

## What people see
**The header**
- **A version pill after the name**: "WFL-2 · Enabled" above, then *Global admins capped* **V2**. The pill says only the version, with no who or when (those stay on the Versions tab).
- **The line under the name goes.** "Version … changed by … on …" is gone, and the rest of the page moves up a line. Two things that sat on it move:
  - **Unsaved changes** becomes an orange pill after the version pill (**V2** **Unsaved changes**), shown only while there are some.
  - **Enabled by … on …** moves to the hover on the *Enabled* status dot.
- **Top right, in this order:** **[Canvas | Sentences]**, **Ask Polaris**, then **Edit details**, **Discard changes** (only while there are unsaved changes), **Save**, **Test**, **Enable/Disable**. Canvas/Sentences and Ask Polaris show only on the Workflow tab; Runs and Versions show the rest. People who can't manage workflows see Canvas/Sentences and Test, as today (no Ask Polaris, Edit details, Save or Enable).
- **The row over the canvas goes, and so does the description**: the canvas starts straight under the tabs.

**The "things to put right" banner goes** (Steve, 29 Nov)
- The red banner over the canvas is removed, on a wide screen and on a phone.
- What's wrong is still shown in three places:
  - **On the blocks**, marked in red as today, with the reason in the block's settings.
  - **On Enable's hover** while it's greyed out. It now **lists what's wrong** rather than "Put its problems right before enabling it": "Before enabling it: choose what starts it; Raise a gap needs a title". It shows up to three, then "and 2 more". This matters for a problem no block shows, such as a blank workflow with no trigger yet.
  - **On the Workflows list**, as "1 problem" under the workflow's name, as today.
- Saving with problems is allowed, as before.

**Edit details**
- **Edit details** opens a small window: **Name** (required) and **What it's for** (optional, a sentence or two). This is the description, so it can now be set and changed on screen.
- **Saving the window saves at once** as a new version with the new name and description, and the title and pill update (V2 → V3). Unsaved changes on the canvas stay unsaved and are untouched. An empty name can't be saved ("Give it a name").

**Where the description shows**
- **On Automation ▸ Workflows, a Description column replaces Starts when**, between Workflow and Status. It shows each workflow's "What it's for" in up to two lines, with the rest on hover, and "—" when there isn't one. It isn't sortable.
- The filter above the list stays, **renamed Trigger** to match the block picker's groups (Triggers / Conditions / Actions, COM-2287). You can still find workflows by what starts them, including "Nothing yet". **(My call.)**
- **Not on the workflow's own page.** It's in the Edit details window, and in a version's window on the Versions tab, because that's the record of what that version said. **(My call:** say if you want it off the version window too.)

**New workflow asks for the name first**
- **New workflow** opens with **Name** (required) and **What it's for** (optional) at the top, then **Start from** as three tiles (*Blank*, *Judge a check's evidence*, *A gap of its own*), the same fixed-size tiles as the menu (COM-2286) with an icon each.
- Choosing a tile without a name asks for it ("Name it to start") and goes no further. With a name it opens the canvas with the name as the page title and the same header as above (Canvas/Sentences, Ask Polaris, Edit details, Cancel, Test, Save).
- Nothing is kept until it's saved, as today (ADR 0155 §6). Saving makes version 1, disabled.
- So "Name it to save it" on the canvas (COM-1861) no longer arises; leaving with unsaved changes still asks first.

**Phone**: the header wraps as today. The canvas is sentences-only on a phone, so there's no switch, and Edit details is in the header like everything else.

## Notes (technical)
- `pages/WorkflowPage.tsx` `WorkflowHeader`: the title becomes `<>{name} <Pill>V{current_version}</Pill></>` using the kit pill (screen conventions: a pill never truncates). Drop the Version `facts`. "Unsaved changes" → pill; "Enabled by" → a `Tooltip` on the `StatusDot` meta. Pass `facts` only if something remains (nothing does).
- `blockedBy` for problems: build the tooltip from `workflow.problems` (their messages, first three + "and N more") instead of the fixed sentence.
- `workflows/builder/WorkflowBuilder.tsx`: remove `ProblemLine` and both its uses (wide and phone). Problem marks on blocks (`problems` → Canvas / SentenceView) stay.
- Remove the `workflow.description` `<Text>` from the Workflow tab panel. Keep it in `VersionModal`.
- Move `SegmentedControl` + Ask Polaris out of `WorkflowBuilder` into header actions: lift `view` and `askOpen` to the page (props or a small context), shown when `tab === 'workflow'`. The same goes for `NewWorkflowPage`.
- Edit details modal: `save.mutateAsync({ name, description, definition: saved.definition })` (the saved definition, not the draft), then patch `edit` so its name and description follow. `useNameToSave` / `NameNeeded` and the builder's `nameRef`/`nameError` go once the name is always set; keep the server's empty-name refusal.
- `NewWorkflowPage`: name + description fields above a `PickerGrid` of `START_OPTIONS`.
- `pages/WorkflowsPage.tsx`: the `trigger` `SortableTh` + `trigger_words` cell → a plain `Table.Th` "Description" + `w.description` (`lineClamp={2}`, `title` for the full text, "—" if null). `WorkflowRowOut.description` is already there. The `FilterButton` label "Starts when" → "Trigger", with the same options and URL key. Drop the `trigger` sort option if it is client-side; if it is a server sort key, leave the API alone.
- Tests: `WorkflowPage`, `WorkflowsPage`, `NewWorkflowPage`, builder tests (the `data-builder-problems` assertions go, and tooltip assertions take their place), the e2e workflow journeys (they fill the Name box today), `screen-conventions.test.ts`.

**Done when:** on staging, as E2E Admin A in E2E Test Company:
- Automation ▸ Workflows has a Description column where Starts when was, with WFL-2's "E2E test: …" in it, and the Trigger filter still narrows the list.
- WFL-2's page shows *its name* **V2** with no line under the title and no description, and Canvas/Sentences, Ask Polaris, Edit details, Save, Test and Disable along the top right. Changing a block shows the Unsaved changes pill.
- A workflow with a problem shows no red banner. The block is marked, and hovering the greyed Enable lists the problem by name.
- Edit details with a new name and a "What it's for" sentence saves at once as V3 with the new title. The list shows the new description, and the canvas change is still unsaved.
- New workflow refuses a starting tile until it has a name, then opens the canvas titled with that name, and Save makes version 1.
- The Browser smoke is green.