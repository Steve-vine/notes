---
id: 01MA6SGH44A849BNTFS71HZM3R
created: 2026-12-19T09:18:16.196363Z
updated: 2026-12-19T09:18:22.165199Z
type: task
title: A Software entry whose release isn't reported reads "Support unknown", not "Supported, no end date", and its Deployed on tab says what the platform reported, not a misleading version
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2639
sprint: szastez
assignee: steve
label:
- bug
priority: medium
task_status: todo
---
Found by Steve on production after v0.53.0 (19 Dec 2026). A defect in COM-2618 (#2607), which is in Review.

## What's wrong
SFT-84 **.NET Framework 4.x (release not reported)** is found on three Azure App Services under AST-184 Live Chat. Azure reports "v4.0" for every .NET Framework 4 app, so the release really isn't known. Two things then mislead:

1. **Software assets ▸ Support reads "Supported, no end date".** COM-2618 treats "release not reported" the same as .NET Framework 4.8's genuine "no end date: follows the Windows it runs on". But 4.x covers 4.5.2–4.6.1 (out of support since 2022) as well as 4.6.2–4.8.1 (supported). The honest answer is "we don't know". As it stands, the entry counts as supported in the Software support figures, an asset's worst-of support (ADR 0150) and the Overview.
2. **The entry's Deployed on tab shows Version found "v4.0"** against Live Chat, which reads as if the apps run 4.0. It's Azure's runtime number, not the release.

## What people see after the fix
- **Support reads "Support unknown: the release isn't reported"** (or similar), with the reason underneath: the platform reports .NET Framework 4 for every 4.x, and support depends on the release. It counts with "Not recorded" / COM-2622's "Support unknown", **not** as supported, wherever support is counted or filtered (Software assets list and filter, Overview, the technology asset's worst-of support, checks).
- **Genuine "no end date" stays as it is.** An entry for a known release whose support has no published end (".NET Framework 4.8: follows the Windows it runs on") still reads "Supported, no end date".
- **Deployed on says what was reported, plainly**: e.g. "Reported as v4.0 (Azure gives this for every .NET Framework 4.x; the release isn't known)", rather than a bare "v4.0" under Version found.
- **A person who knows the release can record it** (rename or edit the entry to 4.8, or type its support dates), and the entry then takes that release's support. Typed dates already win over published ones; check that renaming or editing an entry matched to `runtime:dotnet-framework:4` lets the person say which release it is, without the next discovery read putting it back.

## Done when
- [ ] On production, SFT-84 reads Support unknown (not "Supported, no end date") and shows under the "Support unknown" filter (or Out of support where COM-2622 isn't released yet), not under supported.
- [ ] AST-184 Live Chat's worst-of support reflects the unknown, not "supported".
- [ ] An entry for .NET Framework 4.8 (a known release) still reads "Supported, no end date".
- [ ] The Deployed on tab says "Reported as v4.0", explains it, and doesn't present it as the release.
- [ ] A person can record the real release (or support dates) on the entry, and a later discovery read doesn't undo it.

## Notes
- Code (technical): `core/lifecycle.py` `unreported_release()` returns "Follows the Windows it runs on: the release isn't reported" as a `no_end` reason, and `core/inventory_support.py` `software_support_state()` turns any `no_end` reason into `SoftwareSupportState.no_end_date` (support). Keep the two cases apart: a published no-end-date for a known release is support, while an unreported release is unknown (`not_recorded`, or a new state that COM-2622's "Support unknown" filter includes). `core/discovery/software_view.py:182` shows the reason. `core/discovery/runtimes.py` `_RELEASE_NOT_REPORTED` names the row. The "Version found" on Deployed on is the raw version read from the resource.
- Coordinate with COM-2622 (Support unknown filter), which is in Review. This should land in the same bucket.
- Only `.NET Framework` uses `_RELEASE_NOT_REPORTED` today. Any future product in that table gets the same treatment.
- Likely **independent** (no migration, no API shape change), unless a new support state changes the API enum, which would put it on the chain.
- **Don't start yet**: Steve says no coding on new sprint 141 tasks until he gives the word (19 Dec).