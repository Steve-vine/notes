---
id: 01M9GH8RNT1DG7W6E37CPYP1NM
created: 2026-12-10T17:50:55.674261Z
updated: 2026-12-10T18:55:31.445465Z
type: task
title: 'Matching lists: every row you''ve clicked Match/Attach/Link on keeps its spinner until its own action is done'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2520
sprint: sb9n123
comments:
- id: 01M9GMZ1KNZPT38FAR91PZ93X1
  author: Steve Vine
  at: 2026-12-10T18:55:31.445316Z
  text: 'Merged as PR #2513 (main 03a90ccfc, 10 Dec 18:43 GMT). It covers all five lists: Unmatched, Inventory Discovered, Discovered software, Devices and Secrets Discovered. Each row you click keeps its own spinner until its own action finishes, and a failure shows on that row. CI''s security scan blocked the first push: four tests built a regular expression from a variable. They now match a button''s name by its start (281396c82). Not on staging yet: it deploys with COM-2521, after Devices'' #2509 deploy (~19:50 GMT), and pre-UAT follows.'
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Found by Steve on production, 10 Dec.** On Vulnerabilities → Unmatched, clicking "Match with AST-n" on a row shows a spinner. A match takes a while, so Steve clicks the next row's button. The first row then goes back to its normal button while its match is still running, and only disappears when it finishes. After a few clicks you can't tell which rows you've already clicked, and it invites clicking one twice.

**Steve (10 Dec): this must apply to every list that does matching**, not just Unmatched.

Cause: each list has one action, and a row is busy only if it was the **latest** one clicked, because the mutation's `variables` holds only the last call:
- Vulnerabilities → Unmatched: `vulnerabilities/UnmatchedTab.tsx:420` (`place.variables?.targetId === t.id`)
- Discovered software: `inventory/SoftwareSuggestions.tsx:48` (`match.variables?.id === s.software.id`)
- Devices: `inventory/devices/DeviceLinkParts.tsx:52` (`link.variables?.containerId === s.asset.id`). Coordinate with sprint 140 (Devices - Fleet view), which is also changing this screen.
- Inventory → Discovered: `inventory/DiscoveredSuggestions.tsx` / `DiscoveredRegister.tsx` (Attach to AST-n, Add as its own asset, Discard)
- Secrets → Discovered: `secrets/DiscoveredTab.tsx` (attach / make a secret / discard)

**Done when**
1. On each of the five lists, every row whose Match / Attach / Link / Add / Discard was clicked shows its spinner, with its buttons disabled, until **its own** action finishes, however many are running at once. Build it once (a shared per-row pending hook or component) and use it on all five, so a sixth list gets it for free.
2. When an action finishes, that row leaves the list (or changes) without disturbing rows still running. Their spinners stay.
3. An action that fails puts its row back to normal with the error on that row, not on another.
4. Vitest for the shared piece, plus one test per list: two rows clicked both show busy; the first finishing leaves the second busy; a failure on one row leaves the other busy.

Independent: frontend only.