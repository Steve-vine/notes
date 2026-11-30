---
id: 01M8NQBPHYGF56MRFY4DEAR6SF
created: 2026-11-30T07:57:53.598836Z
updated: 2026-11-30T07:58:25.652612Z
type: task
title: Typing "a" in the block picker's Find a block types the letter; A closes the picker only when the cursor isn't in Find a block
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2303
sprint: sx39tkg
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Independent** (screen only). Steve, 30 Nov, testing sprint 135 on staging (against COM-2287).

## What's wrong
The picker opens with the cursor in **Find a block**. While that box is empty, A closed the picker, as M does the menu. So a search starting with "a" ("action", "access", "alert") closed the picker instead of typing.

## What people see
- **In Find a block, every letter types**, A included, whether or not the box is empty.
- **A closes the picker only from outside Find a block**: after moving onto the groups or the tiles with the arrow keys or Tab.
- **Esc, a click outside or + Add** close it from anywhere, as now.
- **A on the page itself opens the picker** as before, and does nothing while typing in a field.

**Done when:** on staging, opening the picker with A and typing "action" searches for "action" and leaves the picker open. Pressing A while on a tile closes it, and Esc closes it from Find a block.