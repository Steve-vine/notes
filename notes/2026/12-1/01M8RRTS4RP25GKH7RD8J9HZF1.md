---
id: 01M8RRTS4RP25GKH7RD8J9HZF1
created: 2026-12-01T12:21:19.640231Z
updated: 2026-12-02T01:16:16.896861Z
type: task
title: 'A technology asset has one RTO (and RPO): an empty one is filled from the approved BIA, a different one asks to Update or Discard, and the list''s "Needed back within" column becomes RTO with a flag where they differ'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2335
sprint: s5b5ggc
comments:
- id: 01M8SEESY2VJV22W999ER9CBR4
  author: Steve Vine
  at: 2026-12-01T18:39:15.905852Z
  text: |-
    Built and merged: PR #2349 (8ff4c790f on main). Migration 0985_asset_rto_from_bia (after 0984), a backfill only. A discarded BIA figure uses COM-2333's discard memory.

    What people now see:
    - **One RTO and one RPO per technology asset.** "IT's RTO", "what IT can do" and "Can't meet the business need" are gone from the screens, help text and Polaris.
    - **An empty RTO or RPO fills itself** when a BIA is approved, for every system it reaches, and the activity log says so ("RTO filled from RAS-12 · BIA 2026: 1 hour, for LiveChat"). On release, every open asset the current approved BIA reaches with an empty RTO or RPO is filled once.
    - **A different figure asks**, stricter or looser: the asset's RTO/RPO card shows "BIA needs 1 hour (LiveChat) [Update] [Discard]". Discard isn't asked again for the same figure; a later BIA with a different figure asks again. RPO works the same way. Only Inventory managers see the buttons; both choices are logged. A waiting figure also puts the **Updates** pill in the Info column.
    - **Inventory ▸ Technology:** "Needed back within" is now **RTO**, showing the asset's own RTO and sorted by it. A flag marks an RTO that differs from the BIA's; hovering says "BIA needs 1 hour (LiveChat)". "Flagged" for no runbook is no longer part of this column. The Continuity filter reads "RTO differs from the BIA".
    - **Posture ▸ Continuity** reads "RTO longer than the business needs (4 hours against 1 hour)" (and for RPO), even after a Discard. The same wording appears on the asset's Continuity card, a business service's Recovery targets, the CSV/PDF and Polaris. Under each needed figure the system's own figure reads "Its RTO: 8 hours".
    - Polaris can Update or Discard the BIA's figures under the same permission.
    - An asset no approved BIA reaches keeps its RTO, with no flag or prompt.

    Decisions worth Steve's eye:
    - **New service links wait for the next BIA.** For a services BIA, what a service relies on is fixed at approval (ADR 0178 §7), so a new service link counts only at the next approved BIA. Live changes (a dependency added, or data held) fill straight away only for an older BIA's functions.
    - **A cleared RTO/RPO isn't refilled automatically.** The BIA's figure waits on it with Update/Discard instead.
    - **The list's flag covers RTO only** (including an empty RTO the BIA needs). An RPO difference shows via the Updates pill and on the asset's page.
    - ADR 0131 has an Amended block after §3.

    For pre-UAT: it needs an approved BIA in E2E Test Company whose service relies on an asset. Integration tests cover fill, Update, Discard, RPO, the viewer's 403, the Continuity wording and the backfill.
- id: 01M8T55RM0RVHCCH2XR64BMQ5K
  author: Steve Vine
  at: 2026-12-02T01:16:16.896638Z
  text: |-
    Pre-UAT: **Passed, except** the viewer step: Couldn't check (staging 958a8994e, E2E Admin A, E2E Test Company). E2E Test Company already had an approved BIA (RAS-5 · E2E BS 0359, service TAS: RTO 4 hours, RPO 1 hour) that reaches AST-42 and AST-54.

    - **Empty RTO/RPO filled: Passed.** At release both assets' empty RTO and RPO were filled. The activity log on each: "RTO filled from RAS-5 · E2E BS 0359 Business impact analysis: 4 hours, for TAS" and the same for RPO 1 hour. Filling at the moment a BIA is approved wasn't run separately. The release backfill is the same step.
    - **A different value asks: Passed.** I set AST-54 to RTO 8 hours and RPO 2 hours. Its RTO / RPO card at once read "BIA needs 4 hours (TAS) [Update] [Discard]" and "BIA needs 1 hour (TAS) [Update] [Discard]".
    - **Update: Passed.** Update on RTO set it back to 4 hours. Logged as "updated … (from RAS-5 · E2E BS 0359 … (TAS))", 480 → 240.
    - **Discard: Passed.** Discard on RPO kept 2 hours, and the prompt stayed gone after a reload. Logged as "discarded RPO 1 hour from RAS-5 … keeping 2 hours".
    - **Inventory ▸ Technology: Passed.** The column is **RTO**, and "Needed back within" is gone. AST-54 showed "8 hours" with an orange flag whose hover reads "BIA needs 4 hours (TAS)", plus **Updates** in Info. Both cleared once nothing was waiting.
    - **Posture ▸ Continuity: Passed.** It read "RTO LONGER THAN THE BUSINESS NEEDS (8 HOURS AGAINST 4 HOURS)" and "RPO LONGER … (2 HOURS AGAINST 1 HOUR)", with "Its RTO: 8 hours" under each needed figure. After the Discard it still read "RPO longer than the business needs (2 hours against 1 hour)". No "Can't meet the business need" or "what IT can do" anywhere.
    - **A viewer sees no buttons: Couldn't check.** E2E Viewer, Analyst and Access Manager can't open the Inventory at all, and the Viewer can't open Continuity ("You need permission to view risk assessments").
    - Browser smoke on this build is green.

    AST-54 was put back to RTO 4 hours / RPO 1 hour afterwards. Its activity log keeps my test changes.

    Screenshots: ~/compass-uat/sprint-136/COM-2335/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**On the chain, after COM-2333** (reuses its Update / Discard prompt and the Info column's Updates pill; remembers a discarded BIA value: a migration and an API change). Amends ADR 0131 §3 and the COM-1409 reading of an asset's RTO/RPO as "what IT says it can do". Steve, 1 Dec, testing production.

## Steve's view
RTO is an **objective**, not a capability. An asset's RTO and the BIA's figure are the same thing set by two different people: the asset's is what whoever added it decided at the time, and the BIA's is what the business actually needs. So there is one RTO, and the BIA's value is an update to it, treated like the server agent's make and model (COM-2333).

## What's there now
- A technology asset has its own **RTO** and **RPO**, typed in and described as what IT says it can do.
- Separately, the list's **Needed back within** column (and the asset's page) shows the shortest RTO of the approved BIA's services that rely on the system, and *Data loss tolerated* the shortest RPO.
- A red **Flagged** pill appears when the asset's RTO is longer than that ("Can't meet the business need"), when it has none ("No recovery target"), or when it has no runbook.

## What people see
- **One RTO and one RPO per asset.** The words "capability" and "what IT can do" go from the screens, help text and Polaris.
- **An empty RTO or RPO fills itself** from the approved BIA when the BIA is approved, and whenever a service starts relying on the asset. The activity log names the BIA and the service that set it ("RTO filled from the 2026 BIA: 1 hour, for LiveChat"). On release, assets with an empty RTO or RPO that the approved BIA reaches are filled.
- **A different value asks**, exactly as COM-2333's make and model do. On the asset's RTO field, for example:
  **RTO** 4 hours · *BIA needs 1 hour (LiveChat)* **[Update] [Discard]**
  - **Update** sets the asset's RTO to the BIA's.
  - **Discard** keeps the asset's. Compass remembers the discarded value and asks again only if a later approved BIA, or a change in which services rely on the asset, gives a different one.
  - The same applies to RPO. A difference in either direction asks, stricter or looser.
  - Only someone who can manage the Inventory sees the buttons, and both choices are in the activity log.
- **Inventory ▸ Technology:** the **Needed back within** column becomes **RTO**, showing the asset's own RTO. A **flag** beside it marks any difference from the BIA's value, and hovering it says what the BIA needs and which service sets it. A waiting difference also puts the **Updates** pill in the Info column (COM-2333). Sorting is by the asset's RTO.
- **No recovery runbook** stops being part of this column's flag. It stays on the asset's page and on Posture ▸ Continuity. *No recovery target* mostly disappears, because an empty RTO is now filled.
- **Posture ▸ Continuity** reads the same way. Where an asset's RTO is longer than the business needs, including after a Discard, it shows "RTO longer than the business needs (4 hours against 1 hour)" instead of "Can't meet the business need". Polaris's continuity answers use the same words.
- An asset no approved BIA reaches keeps whatever RTO it has, with no flag and no prompt.

**Done when:** on staging, as E2E Admin A in E2E Test Company, with an approved BIA whose service relies on an asset: an asset with no RTO is filled from the BIA and the activity log says so; an asset whose RTO differs shows "BIA needs … [Update] [Discard]" on its RTO, Update sets it, and Discard keeps it without asking again for the same value; RPO behaves the same; Inventory ▸ Technology shows an RTO column (no "Needed back within") with a flag on the differing asset and Updates in Info; Posture ▸ Continuity uses the new wording; a viewer sees no buttons; and the Browser smoke crawl still walks the list and Continuity.