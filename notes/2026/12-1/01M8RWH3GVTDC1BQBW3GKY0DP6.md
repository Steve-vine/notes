---
id: 01M8RWH3GVTDC1BQBW3GKY0DP6
created: 2026-12-01T13:25:56.891667Z
updated: 2026-12-01T20:48:29.698765Z
type: task
title: 'Inventory ▸ Discovered ▸ Software gets an In Inventory view, like Resources: what was found and which Software entry it counts as, filed by a person or a rule'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2339
sprint: s5b5ggc
comments:
- id: 01M8SNVD0TFQXS2BDRYMGAJ4S0
  author: Steve Vine
  at: 2026-12-01T20:48:28.698402Z
  text: |-
    Built and merged: PR #2353 (d285989cb on main; I merged it by hand when GitHub's auto-merge stalled on a green PR). Migration 0987_software_filed_by (after 0986).

    What people now see:
    - **Discovered ▸ Software** has **Awaiting a decision**, **In Inventory** and **Discarded**, like Resources. **Rules** arrives with COM-2340.
    - **In Inventory** lists each piece of discovered software added to the register or matched to an entry, one row per product and major version ("Microsoft Edge 158"). Each row shows the SFT entry it counts as (linked), where it was found, how many technology assets it's on now, who filed it and when.
    - **Who filed it** reads "You", a person's name, "Compass" (Compass recognised it as software already in the register), or "Rule: …" once rules exist.
    - **Discarded** now shows who discarded each piece and when, beside the reason.
    - A **Filed by** filter (A person / A rule / Compass) is in both lists.
    - **Undo**, from a row or a selection, sends software back to Awaiting a decision after a confirmation. The Software entry is never deleted, and Compass won't match that software back to it by itself afterwards.
    - Viewers see both lists but no checkboxes or Undo. The tab's count still counts only what's waiting.
    - Polaris can list what's In Inventory or Discarded, with the entry, filer and date.
    - The Browser smoke now walks Software ▸ In Inventory and Discarded.

    Worth Steve's eye:
    - **Older filings mostly read "Not recorded".** Only past Matches made by editing an entry can be proved from the activity log; past Adds and Compass's own matches weren't logged. On production most existing rows will say "Not recorded".
    - **Undo stops the entry's support dates following the published ones.** It keeps their current values.
    - ADR 0114 has an Amended block.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**On the chain** (a new list of what discovered software was added or matched to, and by whom: an API change). Comes before COM-2340 (software rules), which files into it. Steve, 1 Dec, testing production.

## What's there now
Discovered ▸ **Resources** has *Awaiting a decision*, *In Inventory*, *Discarded* and *Rules*. Discovered ▸ **Software** has only *Awaiting a decision* and *Discarded*. Once a piece of software is added to the Software register, or matched to an existing entry, it leaves Discovered and there's no list of what was found and where it went.

## What people see
- Discovered ▸ Software has the same choices as Resources: **Awaiting a decision**, **In Inventory**, **Discarded** and (from COM-2340) **Rules**.
- **In Inventory** lists each piece of discovered software that's been added or matched, one row per product and major version as found ("Microsoft Edge 158"). Each row shows:
  - the **Software entry** it counts as (SFT-n, linked)
  - where it was found (Agent, Azure…)
  - how many technology assets it's on now
  - **who filed it**: a person, or a rule (named, linked to the rule)
  - when it was filed
- Filters: found in, type, **filed by** (a person / a rule), and words from the name. Same in **Discarded**, which also gains *filed by* and shows the discard reason.
- From an In Inventory row, someone who can manage the Inventory can **undo**: the software goes back to Awaiting a decision. Undo never deletes the Software entry. If nothing else counts as that entry and it has no typed-in installations, it simply reads Not deployed (COM-2338).
- The tab count (COM-2336) still counts only what's awaiting a decision.
- Polaris can list what's In Inventory and Discarded, with who filed it.

**Done when:** on staging, as E2E Admin A in E2E Test Company: adding a piece of discovered software puts it under In Inventory with its SFT entry and "you" as filer; matching one to an existing entry shows that entry; the filed-by filter works in both In Inventory and Discarded; undo sends a row back to Awaiting a decision without deleting the entry; a viewer sees the lists but no undo; and the Browser smoke crawl walks the new view.