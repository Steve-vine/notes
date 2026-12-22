---
id: 01MACFEBFHMSVTEYD77YYBR2YY
created: 2026-12-21T14:17:45.713439Z
updated: 2026-12-22T13:33:36.075945Z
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
- id: 01MAEP8KCT679EYY0H4D3ZH8P9
  author: Steve Vine
  at: 2026-12-22T10:55:26.106191Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Failed. Defect logged: COM-2688.

    Steps and what I saw:
    - I ran the Polaris move as a dry run only (security_feed_move_software, dry_run true). Nothing moved.
    - Moves that look right:
      - SFT-17 Windows Server 2019 becomes the catalogue entry for Microsoft · Windows Server, by its title.
      - SFT-18 SQL Server 2016 becomes the catalogue entry for SQL Server, by its Security Feed link.
      - SFT-31 .NET 10 becomes the catalogue entry for .NET (Runtime), with SFT-32 .NET 8 as release line 8.
      - SFT-27 Windows 11 Pro, SFT-54 7-Zip and SFT-57 Edge become catalogue entries.
      - Links carried over.
    - 18 problems in all. Most are expected: hand-entered entries with no product in the map (PHP, FortiOS, Payroll Portal, Rocky, Ubuntu…), and "Splashtop updater" (map its titles first).
    - COM-2688 covers two that look wrong:
      - The rule "Every version of Microsoft Edge" fails with "A title rule's op is one of is, starts, contains, pattern".
      - Windows 11 Pro 24H2 / 26H2 and Enterprise 23H2 can't become release lines of Windows 11: "its version (24H2) names no release line: 24H2 isn't shaped as shared's rule reads".
    - I couldn't see the Software entry naming the product it is the catalogue entry for: nothing is moved in E2E, so no entry is linked yet.

    For Steve: the production dry run, once COM-2688 is fixed, before anyone applies the move.

    No screenshots (a Polaris answer).
- id: 01MAEZA6YB9WY5S7ZRQ0YBHS02
  author: Steve Vine
  at: 2026-12-22T13:33:36.075737Z
  text: |-
    Pre-UAT recheck, 22 Dec (staging 83a6c5677), E2E Test Company as E2E Admin A: Passed with COM-2688, as far as E2E can show.

    I ran the Polaris move again as a dry run only. Nothing moved.
    - "Every version of Microsoft Edge" now becomes a title rule ("title is “Microsoft Edge” → Microsoft · Edge").
    - Windows 11 Pro 24H2 / 26H2 and Windows 11 Enterprise 23H2 now become release lines 24H2, 26H2 and 23H2 of SFT-27 Windows 11.
    - The moves that were right before still are: SFT-17 Windows Server, SFT-18 SQL Server, SFT-31 .NET with SFT-32 as line 8, SFT-54 7-Zip, SFT-57 Edge.
    - Every line says why in plain words, links included. Problems are down from 18 to 14, all hand-entered entries with no product in the map plus the "Splashtop updater" rule ("map them first").

    Couldn't check: a Software entry naming the product it is the catalogue entry for. Nothing is moved in E2E, so no entry is linked yet.

    For Steve: the production dry run, before anyone applies the move.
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