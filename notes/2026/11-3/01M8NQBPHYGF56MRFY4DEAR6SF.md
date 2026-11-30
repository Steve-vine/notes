---
id: 01M8NQBPHYGF56MRFY4DEAR6SF
created: 2026-11-30T07:57:53.598836Z
updated: 2026-11-30T08:53:16.405919Z
type: task
title: Typing "a" in the block picker's Find a block types the letter; A closes the picker only when the cursor isn't in Find a block
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2303
sprint: sx39tkg
comments:
- id: 01M8NTH2GASSXVP1K8GZBD3NX9
  author: Steve Vine
  at: 2026-11-30T08:53:15.402154Z
  text: |-
    Built: PR #2313 (554413ea6) and follow-up PR #2315 (8a4c681cf). Both are merged, and staging runs 8a4c681cf.

    What people now see:
    - In Find a block every letter types, "a" included, even when the box is empty.
    - A closes the picker from the groups or the tiles. Esc, a click outside and + Add close it from anywhere. A on the page opens it.

    The follow-up: with #2313 alone, A from a group closed the picker, and the workflow page's own A shortcut reopened it 18ms later (I watched this on staging). The page's A now listens only while the picker is closed, as the menu's M does.

    Pre-UAT: Passed (staging 8a4c681cf, E2E Admin A, WFL-3):
    - A opened the picker, and typing "a" in Find a block typed it with the picker still open. Typing "action" searched with the picker open.
    - Esc from Find a block closed it.
    - A from the Actions group closed it and it stayed closed.
    - A on the page opened it again.
assignee: steve
label:
- bug
priority: high
task_status: review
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