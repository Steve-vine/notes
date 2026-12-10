---
id: 01M9GH8RNT1DG7W6E37CPYP1NM
created: 2026-12-10T17:50:55.674261Z
updated: 2026-12-10T19:24:59.200596Z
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
- id: 01M9GPMZD1C0DCS3M3H6ST7VAB
  author: Steve Vine
  at: 2026-12-10T19:24:58.657479Z
  text: |-
    Pre-UAT on staging 31446d289 (Devices Coding's deploy, which includes #2513; deploy and browser smoke green 19:21 GMT). As E2E Admin A, E2E Test Company only, desktop 1440×900.

    How: in the browser I made each action's request wait 8 seconds and then refuse with "Pre-UAT COM-2520: held 8 s then refused on purpose". That way several rows can be seen busy at once and each failure lands somewhere visible, and **nothing in E2E Test Company changed**. I checked that every action request was held before it reached the server.

    1. PASSED: Discovered ▸ Software. I clicked "Match with SFT-18 …" on three rows one after another. All three requests were held at once, all three buttons spinning and disabled, while an untouched row's button stayed free. When they were refused, each row showed its own error line under its button and all spinners cleared, with no toast.
    2. PASSED: Vulnerabilities ▸ Unmatched. "Match with AST-86" on preuat-2484-ipnamed spun and was disabled on its own row, while the 10.20.0.5 row's buttons stayed free. The refusal showed on that row only. 10.20.0.5 has two suggestions, so a click opens the Match window with AST-50 chosen. While the window's Match was held, that row's AST-50 spun, AST-51 was disabled, and the first row stayed free. Its refusal showed on its own row too.
       Note (not a defect): the Match window stays open with its overlay while its own call runs, so another row can't be clicked until it closes. That's the window's existing behaviour.
    3. PASSED: Secrets ▸ Discovered, keys at a source. I clicked Discard on three keys in quick succession: three requests held, each row's own button spinning. Each refusal showed on its own key's row, no spinner left, no toast.
    4. COULDN'T CHECK on staging, because E2E Test Company has nothing to click:
       - Inventory ▸ Discovered: the 2 resources awaiting a decision have no "Attach to AST-n" suggestion.
       - Inventory ▸ Devices: 2,104 devices, none with a suggested asset to link (read from the list).
       - Secrets ▸ Discovered stored copies: E2E Test Company has none, so no Confirm / Not this.
       The frontend tests cover these (a COM-2520 block in DiscoveredRegister, DevicesTab and DiscoveredTab tests), and they share the per-row piece checked above. Steve can look on production: Unmatched with several "Match with" rows clicked quickly, and Devices once suggestions show.

    Screenshots: ~/compass-uat/sb9n123/COM-2520/ (2520-software-three-rows-busy.png, 2520-software-errors-per-row.png, 2520-unmatched-*.png, 2520-secrets-keys-*.png).

    Not released.
assignee: steve
label:
- bug
priority: medium
task_status: review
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