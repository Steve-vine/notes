---
id: 01M9GH8RNT1DG7W6E37CPYP1NM
created: 2026-12-10T17:50:55.674261Z
updated: 2026-12-10T17:50:57.614659Z
type: task
title: 'Unmatched: every row you''ve clicked Match on keeps its spinner until its match is done'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2520
sprint: sb9n123
assignee: steve
label:
- bug
priority: medium
task_status: todo
---
**Found by Steve on production, 10 Dec.** On Vulnerabilities → Unmatched, clicking "Match with AST-n" on a row shows a spinner. A match takes a while, so Steve clicks the next row's button. The first row then goes back to its normal button while its match is still running, and only disappears when it finishes. After a few clicks you can't tell which rows you've already clicked, and it invites clicking one twice.

Cause: the tab has one match action, and a row is busy only if it was the **latest** one clicked (`UnmatchedTab.tsx:420`, `busy={place.isPending && place.variables?.targetId === t.id}`). `variables` holds only the last call.

**Done when**
1. Every row whose Match was clicked shows its spinner, with its buttons disabled, until **its own** match finishes, however many are running at once.
2. When a match finishes, that row leaves the list (or shows its error) without disturbing rows still running. Their spinners stay.
3. A match that fails puts its row back to normal with the error on that row, not on another.
4. The same holds for each row's other actions on the tab (Ignore, Place on…), wherever they show a per-row busy state.
5. Vitest: start two matches on two rows, both show busy; finish the first, it goes and the second is still busy; a failure on one row leaves the other busy.

Independent: frontend only.