---
id: 01MACFDFQ0Q9PX4DAWK63TWB9E
created: 2026-12-21T14:17:17.280571Z
updated: 2026-12-21T14:20:37.725275Z
type: task
title: '[4.1] Every installed title maps to a product, confirmed once per title, instead of being triaged one by one in Discovered ▸ Software'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2672
sprint: shmmcvn
blocked_by:
- 01MACFAJBEV8FP9054MA8JM8SF
assignee: steve
label:
- feature
priority: high
task_status: todo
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