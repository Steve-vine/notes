---
id: 01MAVBQNK40P0Q9G83JZCQC7FP
created: 2026-12-27T09:01:33.156479Z
updated: 2026-12-27T10:41:12.07159Z
type: task
title: The software move never overrules a product's decision with an old discard rule
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2733
sprint: shmmcvn
comments:
- id: 01MAVCEMQ053M6BYXHK93TSEPR
  author: Steve Vine
  at: 2026-12-27T09:14:05.920121Z
  text: |-
    PR: https://github.com/RootCause-IT/compass/pull/2722 (auto-merge on).
    The move now leaves out a product that already has a decision ("nothing to carry: <product> is already <decision> (<ref>)"; "nothing needed" if that's every product). A product the old rule covers only part of is a problem naming the product and how many other titles it would decide. Only a product the rule covers whole and nobody has decided is carried as Not tracked, and the real move writes only what the dry run says. Production dry-run check ("Done when" point 2) is still to do after release.
- id: 01MAVHDZT5FPR84GW64934BTEZ
  author: Steve Vine
  at: 2026-12-27T10:41:07.397613Z
  text: |-
    Pre-UAT on staging 70b96c2cc (deploy + Browser smoke green), E2E Test Company — **Passed (as far as staging allows)**.
    The move dry run runs on the new code: 23 entries, 2 rules, 4 links, 12 problems; it proposes no catalogue rule for any product that already has a decision. E2E has only one discard rule (Splashtop updater), whose titles have no product, so it reads "map them first" — the new "already decided" and "only part of a product" outcomes aren't exercised by E2E's data; they're covered by the three cases in tests/test_software_move.py.
    Still to do (Done when, point 2): Moneypenny's dry run on production after the release carrying COM-2733 — I'll run it and show Steve before any real move.
assignee: steve
label: null
priority: high
task_status: review
---
**Found on production, 27 Dec 2026 (Moneypenny move dry run, after batches 1–13 mapped every title).** The dry run would carry 64 old discard rules over as *Not tracked* catalogue rules on the **whole** product each one's titles now map to, even when:
- the product already has a decision. "Every version of GatewayComponents" would make **Unidentified software** Not tracked (it is Not approved, SMR-841); "Discard: MySQL Connector" would make **MySQL connectors** Not tracked (Approved, SMR-823); others would change the Datadog agent, Azure Monitor Agent, the OMS agent (Not approved, retired) and Visual Studio itself;
- the discarded titles are only part of a product that is tracked on its own. "Discard: Datadog signing keys" decides the whole **Datadog agent**, and "azureotelcollector" the whole **Azure Monitor Agent**.

**Cause.** `core/software_map/move.py` `_plan_catalogue_rule` collects the products of the titles the rule files and writes `{"match": {"products": keys}, "approved": "not_tracked"}` without looking at those products' existing decisions or their other titles. COM-2728 limited it to the titles it files, but a catalogue rule still decides the whole product.

**What changes.** When planning an old add or discard rule as a catalogue rule, each product it would name is checked:
- **Already decided** (by a catalogue rule or a catalogue entry): left out. The move says "nothing to carry: <product> is already <decision> (<ref>)". If every product is left out for this reason, the rule *becomes* "nothing needed".
- **Not decided, but the rule matches only some of the product's titles** (it has other titles the rule doesn't match): left out as a **problem**: "its titles are only part of <product>; deciding the product would decide <n> other titles too: decide the product on screen". The person decides; the move never guesses.
- **Not decided, and the rule matches all of the product's titles**: carried as today.

The dry run shows each outcome. Moving for real writes only what the dry run says.

**Done when**
- In a test, a discard rule whose product already has an Approved catalogue rule carries nothing and says why. A discard rule covering only part of an undecided product is a problem naming the product and the other titles. A discard rule covering the whole of an undecided product still becomes a Not tracked catalogue rule.
- Moneypenny's dry run on production no longer proposes a catalogue rule for any product that already has a decision.
- No migration and no API change: **independent**.