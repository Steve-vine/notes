---
id: 01MACFDFQ0Q9PX4DAWK63TWB9E
created: 2026-12-21T14:17:17.280571Z
updated: 2026-12-21T15:36:22.370285Z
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
assignee: steve
label:
- feature
priority: high
task_status: active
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