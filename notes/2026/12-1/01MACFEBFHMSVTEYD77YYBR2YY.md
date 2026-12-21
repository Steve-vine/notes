---
id: 01MACFEBFHMSVTEYD77YYBR2YY
created: 2026-12-21T14:17:45.713439Z
updated: 2026-12-21T17:26:45.8716Z
type: task
title: '[4.4] Move today''s Software entries, rules, matches and product links into products and the catalogue, keeping every SFT- reference and its history'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2675
sprint: shmmcvn
blocked_by:
- 01MACFDFQ0Q9PX4DAWK63TWB9E
- 01MACFDTR1AGW4HSBA22JXH9HD
- 01MACFE33D8CXC4BM9V395DJN2
comments:
- id: 01MACJXCDBKP1HCVSQHJ2GEY67
  author: Steve Vine
  at: 2026-12-21T15:18:23.915104Z
  text: Track 2 (software and matching). Built by the Track 2 builder started 21 Dec.
assignee: steve
label:
- chore
priority: medium
task_status: active
---
**Route stage 4: software as layers.** Needs [4.1], [4.2] and [4.3]. On the chain.

**Done when**
- Each Software entry becomes a catalogue entry for its product, keeping its SFT- reference, owner, approval, licence, support dates, review and history. Entries that are versions of one product (made by "add version" rules) become release lines of that product.
- Software rules become title→product mappings (match), catalogue rules (add, approved), or "not tracked" (discard).
- Confirmed Security Feed product links carry over to the product.
- Vulnerabilities naming a Software entry keep naming it.
- Polaris's Inventory software tools work on products and the catalogue.
- A dry run on a copy of production lists anything that couldn't be moved, for Steve to decide, before it runs for real.