---
id: 01M8T73K74RW24NMPV1FZJHJBN
created: 2026-12-02T01:50:02.98096Z
updated: 2026-12-02T03:41:22.382061Z
type: task
title: Security Feed ▸ Products counts only live systems for each product, and a decommissioned asset's installed software can still be removed, as its decommission dialog says
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2363
sprint: s5b5ggc
comments:
- id: 01M8TB3CQXJWKJ5NZQ88G2TH7C
  author: Steve Vine
  at: 2026-12-02T02:59:50.653734Z
  text: |-
    Built and merged: PR #2374 (2bcb6e1c2 on main). No migration or API change. One frontend run failed on an unrelated timer error in SampleReview.test.tsx (all tests passed) and went green when re-run.

    What people now see:
    - **Security Feed ▸ Products ▸ Systems** counts only live technology assets. An installation on a decommissioned asset drops out, and software installed only on decommissioned assets reads 0.
    - **The count now includes discovered systems.** Systems where discovery found the software count as well as typed ones, each counted once, the same as the matches and the Software register. Before, it counted typed installations only, so **some numbers will rise** (e.g. 3 → 4 where discovery found a fourth box; the matches already said 4).
    - **Remove on a decommissioned asset.** People who manage the Inventory see **Remove** on each piece of typed installed software. It asks for a short reason, which the asset's activity log keeps ("removed installed software SFT-7 PHP from AST-9 · Test box (decommissioned) — Box scrapped").
    - Adding software and editing licence counts stay closed on a decommissioned asset. Discovered software, and software kept from the Entra ID device, still can't be removed there.

    Decisions:
    - **Removal, not a dialog change.** ADR 0072 §6 (as amended by COM-1758) already says a decommissioned asset is "closed for change, not for clearing up", with typed installations among the links that come off with a reason. So the dialog was right and the card was wrong; no ADR change.
    - **The one-click remove refuses on a decommissioned asset** and asks for a reason; Polaris gets the same answer there.
    - **Removing a Windows release kept from the Entra ID device is refused from either end.** Before, removing it from the software side deleted it, and the next sync brought it back.

    Staging check after the redeploy.
- id: 01M8TDFE2EXPCH95N6EQV0Z76F
  author: Steve Vine
  at: 2026-12-02T03:41:22.381868Z
  text: |-
    Pre-UAT: **Passed** (staging 2bcb6e1c2, E2E Admin A, E2E Test Company)

    1. Security Feed ▸ Products: PHP · 8.2.20 (SFT-15) read 1 system to start with (it read 2 in the earlier pre-UAT). SFT-15 is deployed on 1 live asset, AST-32.
    2. I made AST-73 "COM-2363 pre-UAT box" and added SFT-15 PHP to it. PHP then read 2.
    3. I decommissioned AST-73. PHP went back to 1, so only live systems count.
    4. On the decommissioned AST-73, Installed software showed a Remove button on PHP, and there was no Add software. Remove opened "Remove SFT-15?" with a required Reason: "AST-73 is decommissioned: say why, for the activity log". Remove stayed greyed out until I typed a reason.
    5. With the reason "COM-2363 pre-UAT: box scrapped", PHP came off, and the card read "No software recorded on this technology asset." The activity log reads "removed installed software SFT-15 PHP 8.2.20 from AST-73 · COM-2363 pre-UAT box (decommissioned) — COM-2363 pre-UAT: box scrapped".

    Clean-up: I then deleted AST-73, which the decommission dialog allows once its links are off. Nothing is left behind.

    Screenshots: ~/compass-uat/sprint-136/COM-2363/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen + read logic, no migration). Found in sprint 136's pre-UAT of COM-2338 on staging (958a8994e), 2 Dec.

## What happens
- COM-2338 made the Security Feed match only software installed on **live** technology assets, and name only live systems. But **Security Feed ▸ Products** still shows PHP "on 2 systems", counting an installation on a decommissioned test asset.
- On a **decommissioned** asset, installed software has no **Remove** button, though the decommission dialog says its links can still be removed.

## What should happen
- Products counts and lists only live systems for each product, the same as the matches. A product installed only on decommissioned assets reads as not installed anywhere live.
- A decommissioned asset's installed software can be removed by whoever manages the Inventory (history kept), as the dialog says. Or, if it shouldn't be removable, the dialog stops saying so: pick whichever matches ADR 0072's decommission rules and say which in the PR.

**Done when:** tests cover the Products count leaving out decommissioned assets, and the Remove behaviour; on staging, PHP's Products row counts live systems only.