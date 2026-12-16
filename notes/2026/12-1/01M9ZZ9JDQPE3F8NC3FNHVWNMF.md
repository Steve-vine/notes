---
id: 01M9ZZ9JDQPE3F8NC3FNHVWNMF
created: 2026-12-16T17:44:38.583042Z
updated: 2026-12-16T22:47:27.815048Z
type: task
title: 'Asset Software tab: a row not in the Software register shows its likely register entry, with Match (and Add to register) right there'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2582
sprint: szastez
blocked_by:
- 01M9ZXMXBSWHGS457CF4V7NFTR
comments:
- id: 01MA0GKY4BEK5WM8FZFN9JC94J
  author: Steve Vine
  at: 2026-12-16T22:47:24.043081Z
  text: |-
    Done — merged in PR #2572 (681e27edb).

    What people now see: on a technology asset's Software tab, a row that isn't in the Software register yet says which entry it most likely is, e.g. "Likely Ubuntu 22.04 (SFT-24) · the same edition". Someone who can manage Inventory can file it there and then:
    - Match: confirms that entry. The window says how many technology assets the software was found on, that all of them (and any found later) count as that entry, and that it can be undone on Discovered ▸ Software ▸ In Inventory.
    - Other…: the same Match window Discovered ▸ Software uses, to pick another entry, with "Add to Software as new…" inside it.
    - Add to register… (when there's no likely entry): the New software asset form, filled in from what was found.
    After either one the tab and its counts refresh. People who can only view see the likely line but no buttons. Discard and Undo stay on Discovered ▸ Software.

    Checks: three new screen tests (Match and recount; Add, and Other… → Add as new; a viewer sees no buttons), type check, lint, and the full front-end suite. Its few failures were timing-only, in unrelated flowchart tests on a heavily loaded machine. CI went green before the merge.

    For the pre-UAT: it needs an E2E Test Company asset that has software not yet in the register. I haven't checked staging data for one.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing v0.50.0 on production, 16 Dec 2026.

## What's wrong
On **AST-183 Twingate Connectors ▸ Software**, "Ubuntu 22.04" reads **Not in Software register**, although **SFT-24 Ubuntu 22.04 LTS** is in it. Compass already knows the likely match: Discovered ▸ Software names SFT-24 as "the same product and version, another edition". But the asset's Software tab doesn't say so. To fix it you have to know to go to Discovered ▸ Software, find the item and match it there. The same goes for "Ubuntu 24.04" (likely SFT-10 Ubuntu 24.04 LTS) and anything else waiting to be filed.

## What people see after the fix
On a technology asset's Software tab, a row **not in the Software register**:
- **Has a likely entry:** under the name it reads **"Likely Ubuntu 22.04 LTS (SFT-24) · the same product and version, another edition"**, the reason being the one Discovered ▸ Software gives. Beside it are two buttons:
  - **Match**: confirms it, as Match does on Discovered ▸ Software. The discovered software then counts as SFT-24 everywhere: on this asset, on every other asset it was found on, and on any found later.
    - The confirmation says how far it reaches: "Ubuntu 22.04 was found on 3 technology assets. Matching it counts all of them as SFT-24 Ubuntu 22.04 LTS."
    - It's undone as on Discovered ▸ Software.
  - **Other…**: opens the same choice Discovered ▸ Software offers, to match it to a different entry or add it to the register as new.
- **Has no likely entry** (e.g. "Ubuntu 26.04"): one button, **Add to register…**, opening the same add form as Discovered ▸ Software with what's known filled in (name, publisher, type, support dates).
- **After Match or Add**, the row becomes a register row (Ref, support, licences) at once, and the "Not in Software register" view count drops.
- Shown only to people who may file discovered software, the same right as on Discovered ▸ Software. Everyone else sees the likely entry as text, without buttons.
- **Discard** stays on Discovered ▸ Software only. Discarding affects the whole company and needs a reason, so it isn't a one-click action on one asset.

## Done when
- [ ] On production, AST-183's Software tab shows "Likely Ubuntu 22.04 LTS (SFT-24)" on Ubuntu 22.04 with Match. Matching it turns the row into SFT-24, and Discovered ▸ Software ▸ In Inventory lists it as matched by Steve.
- [ ] Ubuntu 26.04 offers Add to register…, prefilled, and adding it makes it a register row.
- [ ] Someone without the right sees the likely entry but no buttons.
- [ ] The Match confirmation names how many assets it reaches.
- [ ] Tests: a row with a likely entry, Match; a row with none, Add; no right, no buttons; the counts update.

## Notes
- The read behind those rows (`DiscoveredSoftwareOut`) already carries `suggested_match` and `suggestions`. Match and Add reuse Discovered ▸ Software's existing actions, so this is likely front end only and **independent**.
- Works alongside COM-2579, which gives these same rows their machines. Same file; build after COM-2579 or merge carefully.
- Code: `inventory/SoftwareTab.tsx` (`UnregisteredRow`), the Discovered ▸ Software match / add components (reuse, don't copy).
