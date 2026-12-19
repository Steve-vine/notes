---
id: 01MA6SGH44A849BNTFS71HZM3R
created: 2026-12-19T09:18:16.196363Z
updated: 2026-12-19T12:16:21.743445Z
type: task
title: A Software entry whose release isn't reported reads "4.x" and "Support unknown", and when a person sets the real release Compass looks up that release's support
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2639
sprint: szastez
comments:
- id: 01MA7056BX1K8K053TSSA6MAMT
  author: Steve Vine
  at: 2026-12-19T11:14:24.765592Z
  text: |-
    Built and merged (#2630, f568110e3, 19 Dec). On the chain: migration 1056_release_not_reported, plus two new read-only fields on the Software entry. ADR 0198 amended.

    What changed:
    - .NET Framework found as "v4.0" now reads Support unknown, not "Supported, no end date". The reason shows on the entry's support tile, on its Discovered row, and in Polaris's answer: "Its release isn't reported: every 4.x reads as 4, and support depends on the release". It counts with Support unknown everywhere: the register and its filter, the Overview, and an asset's worst-of support.
    - It's named ".NET Framework 4.x". The migration renames SFT-84's generated version "4.x (release not reported)" to "4.x" and takes off the old reason. A version or date somebody typed is left alone.
    - Deployed on shows "Reported as v4.0", with "Every 4.x release is reported this way, so it isn't the release" under it.
    - Setting the release works. Edit the version to 4.8 and it reads "Supported, no end date". Edit it to 4.6.1 and it reads Out of support, with 26 Apr 2022 filled in and followed. Put it back to "4.x" and the followed date goes, so it reads Support unknown again. The entry keeps what discovery matches it to, so the App Services stay on Deployed on, and the daily refresh leaves it as set. A typed date still wins. Only releases Microsoft publishes count: "4.9.9" is ignored.
    - A known 4.8 entry is unchanged.

    Tests: API round trip 4.x → 4.8 → 4.6.1 → 4.x plus the daily refresh; typed date wins; the migration up and down; and the existing .NET, Azure, known-support and Discovered tests updated. Backend unit suite: 6159 passed. Frontend tests for the detail page added.

    To check on staging after deploy: E2E has no .NET Framework 4.x entry, so this needs production (SFT-84 under AST-184 Live Chat) after release. The migration renames SFT-84 to "4.x" at the upgrade.
- id: 01MA73PM7FKCCPXNNFAFB79W7P
  author: Steve Vine
  at: 2026-12-19T12:16:21.743167Z
  text: |-
    Pre-UAT: **Couldn't check** (staging 40ce27706). Staging has no .NET Framework entry anywhere: E2E Test Company has only .NET 8 and .NET 10, and Test Company has none. Nothing on staging discovers App Service's "v4.0" ("4.x"), so the journey can't be tried here. The migration ran in the deploy without trouble; it's covered by its own test. The behaviour is covered by test_release_not_reported.py and the Software entry page test.

    What Steve should look at on production after release:
    1. Inventory ▸ Software assets ▸ the .NET Framework 4.x entries. The version reads "4.x" (no longer "4.x (release not reported)"), and support reads Support unknown with the reason "Its release isn't reported…", not "Supported, no end date".
    2. Deployed on: each App Service shows "Reported as 4.x".
    3. Edit one, set its version to 4.8, save. It reads "Supported, no end date" with .NET Framework 4.8's reason. Set 4.6.1 and it reads that release's end of support. A made-up release ("4.9.9") stays Support unknown.
    4. Discovered ▸ Software: the .NET Framework 4.x row says "Support unknown" and why.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found by Steve on production after v0.53.0 (19 Dec 2026). A defect in COM-2618 (#2607), which is in Review.

## What's wrong
SFT-84 **.NET Framework 4.x (release not reported)** is found on three Azure App Services under AST-184 Live Chat. Azure reports "v4.0" for every .NET Framework 4 app, so the release really isn't known. Four things go wrong from there:

1. **Software assets ▸ Support reads "Supported, no end date".** COM-2618 treats "release not reported" the same as .NET Framework 4.8's genuine "no end date: follows the Windows it runs on". But 4.x covers 4.5.2–4.6.1 (out of support since 2022) as well as 4.6.2–4.8.1 (supported), so the honest answer is "we don't know". As it is, the entry counts as supported in the Software support figures, an asset's worst-of support (ADR 0150) and the Overview.
2. **The entry's Deployed on tab shows Version found "v4.0"** against Live Chat, which reads as if the apps run 4.0. It's Azure's runtime number, not the release.
3. **The name is long.** "4.x (release not reported)" takes up room in the list. Steve: "4.x" is enough for an unknown release, so drop "(release not reported)".
4. **Setting the real release by hand changes nothing about support.** An entry's support is looked up from what discovery matched it to (here ".NET Framework 4, release not reported"), never from its Version. If someone who knows the apps run 4.8 edits the entry's version to 4.8, it still reads "follows Windows: the release isn't reported". The only option today is to type the support dates by hand, and 4.8 has no end date to type.

## What people see after the fix
- **The list says ".NET Framework 4.x"**, with no "(release not reported)". The reason shows on the entry's own page and in the support explanation, not in the name.
- **Support reads "Support unknown"**, with the reason on hover and on the page: the platform reports .NET Framework 4 for every 4.x, and support depends on the release. It counts with "Not recorded" / COM-2622's "Support unknown", **not** as supported, wherever support is counted or filtered (Software assets list and filter, Overview, a technology asset's worst-of support, checks).
- **A known release with no end date stays as it is.** ".NET Framework 4.8: follows the Windows it runs on" still reads "Supported, no end date".
- **Deployed on says what was reported, plainly**: "Reported as v4.0 (Azure gives this for every .NET Framework 4.x)", not a bare "v4.0" under Version found.
- **Setting the release works.** When a person edits the entry's version from "4.x" to a release Compass knows (4.8, 4.6.1…), Compass looks up that release's published support. 4.8 becomes "Supported, no end date"; 4.6.1 becomes Out of support with its end date. The entry keeps its link to what discovery finds (the three App Services stay on Deployed on), and the next discovery read doesn't put "4.x" back. Clearing the version back to "4.x" returns it to Support unknown. Typed support dates still win over looked-up ones, as today.

## Done when
- [ ] On production, SFT-84 is listed as ".NET Framework 4.x" and reads Support unknown, not "Supported, no end date". It shows under the "Support unknown" filter (or Out of support until COM-2622 is released), not under supported.
- [ ] AST-184 Live Chat's worst-of support reflects the unknown, not "supported".
- [ ] Editing SFT-84's version to 4.8 makes it read "Supported, no end date"; editing it to 4.6.1 makes it read Out of support with 4.6.1's end date. Either survives the next discovery read, and Deployed on still lists the three App Services.
- [ ] The Deployed on tab says "Reported as v4.0", explains it, and doesn't present it as the release.
- [ ] A known-release entry for .NET Framework 4.8 is unchanged.

## Notes
- Code (technical): `core/lifecycle.py` `unreported_release()` returns "Follows the Windows it runs on: the release isn't reported" as a `no_end` reason, and `core/inventory_support.py` `software_support_state()` turns any `no_end` reason into `SoftwareSupportState.no_end_date` (support). Keep the two apart: a published no-end-date for a known release is support, and an unreported release is unknown (`not_recorded`, or a state COM-2622's filter includes). `core/discovery/runtimes.py` `_RELEASE_NOT_REPORTED` names the row: change it to "{major}.x". `core/discovery/software_view.py:182` shows the reason.
- Point 4: `lifecycle.fill()` / `follow()` / `published()` look up dates by `SoftwareAsset.discovery_key` only (`runtime:dotnet-framework:4`), and the entry's typed version is ignored. One approach: when the key is an unreported-release key and the entry's version names a release, look up `runtime:dotnet-framework:<release>` (via `_dotnet_framework_cycle`) for its dates, keeping `discovery_key` as it is so discovery still matches. Any product in `_RELEASE_NOT_REPORTED` gets the same rule.
- Renaming SFT-84 on production: its current version text "4.x (release not reported)" was set by COM-2618's rename. Whatever migrated it then should rename it to "4.x" here, or the name follows on the next read if names follow the row.
- Coordinate with COM-2622 (Support unknown filter), which is in Review.
- Likely **independent** (no migration, no API shape change), unless a new support state changes the API enum or the rename needs a data migration, in which case it goes **on the chain**.
- **Don't start yet**: Steve says no coding on new sprint 141 tasks until he gives the word (19 Dec).