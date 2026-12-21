---
id: 01MACFE33D8CXC4BM9V395DJN2
created: 2026-12-21T14:17:37.13333Z
updated: 2026-12-21T17:26:44.742062Z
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
assignee: steve
label:
- feature
priority: medium
task_status: active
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