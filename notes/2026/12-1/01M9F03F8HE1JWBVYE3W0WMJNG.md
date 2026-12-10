---
id: 01M9F03F8HE1JWBVYE3W0WMJNG
created: 2026-12-10T03:31:41.969389Z
updated: 2026-12-10T04:37:11.967349Z
type: task
title: 'Inventory: linking a technology asset to its Entra ID device (by hand, by Accept suggestions, or by Compass) shows on the asset''s History, as moving and unlinking already do'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2505
sprint: sb9n123
comments:
- id: 01M9F0SAF3KMKBBSRD2TCSG87W
  author: Steve Vine
  at: 2026-12-10T03:43:37.95498Z
  text: 'Built, PR #2492 (independent; no migration, no API change). A device link or unlink is now filed on its asset, so the asset''s History says when the device was linked and unlinked, however it happened: by hand, through Accept suggestions, or by Compass. The words are unchanged, and Admin ▸ Activity still lists every line. Earlier lines stay where they were. Local: the device, activity and Polaris inventory tests pass (55, integration), and the unit suite passes (5,500). Auto-merge is on; then staging and pre-UAT.'
- id: 01M9F3TX1VZ17VFT72NJG9ZYH7
  author: Steve Vine
  at: 2026-12-10T04:36:55.483754Z
  text: |-
    Pre-UAT (Claude, staging 276604e2f, Browser smoke green, E2E Test Company as E2E Admin A): **Passed**

    - On Inventory ▸ Devices ▸ Linked I unlinked CND1335C81 from AST-85, with a reason. Then on Not linked I pressed its "Link to AST-85 CND1335C81: its name CND1335C81" suggestion.
    - AST-85's History tab now shows both lines, newest first: "linked AST-85 to its Entra ID device CND1335C81" and "unlinked AST-85 from its Entra ID device CND1335C81: Pre-UAT COM-2505: unlink then link again". They sit under the earlier "moved Entra ID device CND1335C81 from AST-85 to AST-86" line.
    - The wording is unchanged. Links made before this fix (03:21 and 03:23 today) stay in Admin ▸ Activity only, as planned (no backfill).

    Couldn't check: a link made by Compass itself (name and serial number). That needs Intune serial numbers, i.e. production with the Intune permission. It goes through the same record, so it files the same way.

    Screenshot: ~/compass-uat/sb9n123/COM-2505/2505-history.png
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in Claude's pre-UAT of COM-2494 on staging (10 Dec). Fix-forward.

## What's wrong
On an asset's History tab, moving a device to another asset and unlinking it with a reason both show. But **linking** a device doesn't: whether by hand (the Devices tab or the asset's Entra ID device card), through Accept suggestions, or by Compass itself (name and serial number). An unlink without a reason is also missing. Those lines are only in Admin ▸ Activity.

So an asset's History can say "moved Entra ID device CND1335C81 to AST-86 from AST-85" with no earlier line saying it was ever linked to AST-85.

Example on staging: "linked AST-85 to its Entra ID device CND1335C81" (10 Dec 03:21 and 03:23) is not on AST-85's History.

Discovered resources (COM-2492) already file their attach lines on the asset; only devices are affected.

## Done when
- [ ] Every device link and unlink, however made, shows on the asset's History with the same words as today ("linked AST-85 to its Entra ID device CND1335C81").
- [ ] Admin ▸ Activity still lists them, under the asset's company.
- [ ] A test covers it.

## Notes (implementation)
- `TechnologyAssetDevice.audit_entity()` → `("containers", self.container_id)`, the COM-2040 pattern (as `ContentBusinessService` does). The summary is unchanged.
- Earlier lines stay where they were filed; no backfill.
- **Independent:** no migration, no API change.
