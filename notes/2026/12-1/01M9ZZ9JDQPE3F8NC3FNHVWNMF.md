---
id: 01M9ZZ9JDQPE3F8NC3FNHVWNMF
created: 2026-12-16T17:44:38.583042Z
updated: 2026-12-16T21:49:00.315605Z
type: task
title: 'Asset Software tab: a row not in the Software register shows its likely register entry, with Match (and Add to register) right there'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2582
sprint: szastez
blocked_by:
- 01M9ZXMXBSWHGS457CF4V7NFTR
assignee: steve
label:
- improvement
priority: medium
task_status: active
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
