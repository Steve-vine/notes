---
id: 01MACFDFQ0Q9PX4DAWK63TWB9E
created: 2026-12-21T14:17:17.280571Z
updated: 2026-12-22T10:55:03.912144Z
type: task
title: '[4.1] Every installed title maps to a product, confirmed once per title, instead of being triaged one by one in Discovered ▸ Software'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2672
sprint: shmmcvn
blocked_by:
- 01MACFAJBEV8FP9054MA8JM8SF
comments:
- id: 01MACJX3Y2WN5X3CSKD0FHTPWV
  author: Steve Vine
  at: 2026-12-21T15:18:15.234203Z
  text: Track 2 (software and matching). Built by the Track 2 builder started 21 Dec.
- id: 01MACT85F1M2XDBVSW6WDYMFMG
  author: Steve Vine
  at: 2026-12-21T17:26:37.281104Z
  text: |-
    Merged in PR #2652 (e2f12831b). Migration 1058_software_map.

    What changed:
    - Discovered has a new Products view. It has three lists:
      - To map: installed titles with no product, the most machines first, each with its versions and sources one per line.
      - Products: each product with how many titles and machines it covers. Clicking one shows every machine it's on, at which version and from which source.
      - Waiting for approval.
    - Compass ships a shared map of 34 products and 36 title rules. Each company adds its own rules (SMR-n), and can make a new product when the map has none.
    - A rule is proposed by a person with the Inventory register right or by Polaris, and approved or rejected by someone with the Inventory admin or Vulnerabilities admin right. Proposing previews what it changes: titles newly mapped, moved or left without a product, on how many machines. A rejected proposal isn't offered again for that title.
    - Every Monday at 04:10 a scheduled pass drafts proposals for unmapped titles through the Security Feed's product suggestions. It only drafts; a person approves.
    - Polaris (Security Feed area) can list the queue, find products, preview, propose, approve, reject and withdraw. Approving always asks first.

    Calls made:
    - Findings don't follow the map yet. That waits for inference, COM-2676.
    - The queue's "disagreement" and "false positive" items wait for coverage, COM-2671 and COM-2668.
    - Fixed forward in the same PR: a test that keeps Collection feed tools from approving now leaves the Security Feed's own tools to their area.
- id: 01MAEP7XQ89WN6X79PNX2BRQKC
  author: Steve Vine
  at: 2026-12-22T10:55:03.911886Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw:
    - Inventory ▸ Discovered ▸ Products has four views: To map 42 · Versions to read 0 · Products 15 · Waiting for approval 0.
    - To map reads "42 titles with no product, 15 of 57 titles mapped". Rows show Title, On, Versions, Found by and Proposals, each with "Propose a product". For example: osquery, 2 servers, 5.24.1 / 5.24.1-1.linux, Server agent.
    - "Propose a product for "osquery"" says "Nothing changes until someone with the Inventory or Vulnerabilities admin right approves it". It offers:
      - When the title Is
      - A product in the map, or A new product (Vendor, Product, Edition)
      - Evidence
    - I proposed a new product osquery · osquery. It showed under Waiting for approval as SMR-1, by E2E Admin A on screen.
    - Decide previewed "Approving it changes · 2 titles newly mapped, on 3 machines: osquery (2 machines): no product → osquery · osquery …".
    - I rejected it with the reason "Pre-UAT 22 Dec test proposal only; not a real decision" ("It isn't offered again for this title"), so nothing was mapped.

    Screenshots: ~/compass-uat/sprint-144/COM-2672/
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 4: software as layers.** Needs ADR [0.2]. On the chain.

**Why**
Today every title a source finds waits in Discovered ▸ Software for someone to add, match or discard it (806 device-only titles were waiting on 21 Dec). The same title can become two Software entries (the FileZilla SFT-252 / SFT-181 case). And a Software entry is both "what's installed" and "what we decided about it".

**Done when**
- What's installed is kept automatically, per machine: title, publisher, version and source. Nobody triages it.
- Each title maps to a **product**: vendor, product, edition (runtime, SDK, desktop runtime, driver…) and release line. The map is shared across companies; each company can add to it.
- Polaris proposes the product for a new title; a person confirms once per title, never per machine or version. Titles nobody has mapped are listed, most widespread first.
- A product shows every machine it's on, at which version, from which source.
- Today's Software rules that only match titles to entries become entries in the map (see [4.4]).

**Keeping the map up to date (added 21 Dec 2026)**
- **A maintenance queue**, built by Compass, lists only what needs a person, sorted by how many machines each item affects:
  - titles with no product;
  - titles whose mapping a detecting source contradicts (for example, Automox names a different product);
  - mappings a False positive called into question.

  The same queue also carries the version-table items from [4.2] ("can't compare" versions, unclear release lines), so there's one place to work through.
- **Polaris tools:** list the queue; propose a mapping, or a pattern covering many titles (for example, "every JetBrains IDE"), with the evidence (titles and publishers seen in the estate, vendor naming); **preview** what the mapping changes (machines, products, findings that appear, move or go); approve; reject with a reason. Rejected proposals aren't offered again for the same title.
- **Nothing applies without a person's approval.** Polaris acts as whoever is connected, and approving needs the Inventory admin right (or the Vulnerabilities admin right), so a viewer can't change matching through Polaris. Each approval is recorded in Activity as made by that person, via Polaris.
- **A scheduled pass** (for example, weekly) may draft proposals and leave them waiting for approval. It can never approve.
- **The shared map is owned separately.** Compass ships the shared map, curated and changed through Compass releases. Each company's own additions are maintained in-app through Polaris. A company mapping can be put forward to join the shared map.