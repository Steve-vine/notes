---
id: 01MACFEBFHMSVTEYD77YYBR2YY
created: 2026-12-21T14:17:45.713439Z
updated: 2026-12-21T19:09:22.210689Z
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
- id: 01MAD049X28Z9KKR802Q1CV5A2
  author: Steve Vine
  at: 2026-12-21T19:09:22.210482Z
  text: |-
    Merged in PR #2656 (d32f868bb). No migration.

    What changed:
    - An Inventory admin can move today's Software entries, rules and product links into the new model: products, catalogue entries and decision rules. It runs as a dry run first, which lists what would move and every problem it found, and changes nothing. Only an explicit "move" applies it. Running it again moves nothing twice.
    - Each product's catalogue entry is an existing Software entry. When several entries are versions of one product, the "every version" entry, or failing that the oldest, becomes the catalogue entry. The others become its release lines, with their support dates copied across.
    - Match rules become title rules on the software map. Approve and Not approved rules become decision rules over the products their titles map to. Discard rules become "Not tracked" decision rules.
    - Nothing is deleted. A rule the new model can't express (by kind, where found, or a version range) is listed as a problem and left as it is.
    - Polaris: security_feed_move_software (dry run by default; asks before applying; Inventory admin only). A Software entry's details now say which product it is the catalogue entry for.

    Still to do: once this is deployed, someone with Inventory admin runs the dry run on production through Polaris, and Steve reviews the problems before anyone applies it.
assignee: steve
label:
- chore
priority: medium
task_status: review
---
**Route stage 4: software as layers.** Needs [4.1], [4.2] and [4.3]. On the chain.

**Done when**
- Each Software entry becomes a catalogue entry for its product, keeping its SFT- reference, owner, approval, licence, support dates, review and history. Entries that are versions of one product (made by "add version" rules) become release lines of that product.
- Software rules become title→product mappings (match), catalogue rules (add, approved), or "not tracked" (discard).
- Confirmed Security Feed product links carry over to the product.
- Vulnerabilities naming a Software entry keep naming it.
- Polaris's Inventory software tools work on products and the catalogue.
- A dry run on a copy of production lists anything that couldn't be moved, for Steve to decide, before it runs for real.