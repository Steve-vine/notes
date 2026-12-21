---
id: 01MACFE33D8CXC4BM9V395DJN2
created: 2026-12-21T14:17:37.13333Z
updated: 2026-12-21T18:08:29.090543Z
type: task
title: '[4.3] Decisions about software are made once per product (approved, not approved, not tracked) and apply by rule to whatever is installed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2674
sprint: shmmcvn
blocked_by:
- 01MACFDFQ0Q9PX4DAWK63TWB9E
comments:
- id: 01MACJXAW6ZJ01QEARQBVNBK4G
  author: Steve Vine
  at: 2026-12-21T15:18:22.342443Z
  text: Track 2 (software and matching). Built by the Track 2 builder started 21 Dec.
- id: 01MACWMTD27JCS763MCZ4Q1C5Q
  author: Steve Vine
  at: 2026-12-21T18:08:29.09038Z
  text: |-
    Merged in PR #2655 (69125d342). Migration 1060_software_catalogue.

    What changed:
    - Discovered ▸ Products has a Decision column: Not approved, Exception, Exception ended, Not tracked, Approved, or No decision. Each says what set it: "set on SFT-12" or "by rule SMR-9".
    - A product's window shows its decision and reason, and its catalogue entry. The catalogue entry is a Software entry, linked or unlinked there, and holds approval, owner, licence and review, as today. It can exist with nothing installed.
    - The window also records support dates per release line (for example, line 3.11). Each machine's row says its support, read from the line installed on it. A technology asset's support stays the worst of its own and its software's (ADR 0150), now read by release line.
    - "Propose a decision rule" in the window applies one decision to every product it matches: by product, vendor, name or publisher, for example "publisher Random Salad → Not approved". It previews which installed products it decides, and on how many machines. Someone with an admin right approves it. A product's own entry still decides ahead of any rule. A product nobody decided on has no decision, and nothing has to be created for it.
    - A technology asset's Software tab and a device's installed software open with a red notice when something not approved (or whose exception has ended) is installed. It names the product, how it's listed on that machine, its version and the reason.
    - "Not tracked" is a fourth approval choice on Software entries. The software stays listed where it's installed, with no decision expected.
    - Polaris can propose and preview decision rules.

    Calls made:
    - The catalogue entry is the existing Software entry, not a new register, so SFT- references and history stay put. Moving today's entries over is COM-2675.
    - "Out of support, no fix" (COM-2677) will read these release lines.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Route stage 4: software as layers.** Needs [4.1]. On the chain.

**Why**
Today, deciding about software means creating a Software entry per title (the games: 18 rules and 34 entries, SFT-326–359), and anything nobody decides keeps waiting.

**Done when**
- The **software catalogue** holds decisions per product: approved, not approved, exception or not tracked, plus owner, licence (model, count, cost), review date, and support dates per release line.
- Rules apply a decision to every matching product automatically. For example, "consumer games → Not approved" or "publisher Random Salad → Not approved". A product with no decision simply has none: nothing has to be created for it, and it still shows where it's installed.
- "Not approved" shows on every machine it's installed on, so the person removing it knows exactly what to look for.
- A catalogue entry can exist with nothing installed (licences held, "Not deployed"), as today.
- Out-of-support follows from the release line installed: a technology asset's support is still the worst of its own and its software (ADR 0150).