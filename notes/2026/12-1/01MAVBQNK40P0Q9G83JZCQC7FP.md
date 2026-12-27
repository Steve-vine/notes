---
id: 01MAVBQNK40P0Q9G83JZCQC7FP
created: 2026-12-27T09:01:33.156479Z
updated: 2026-12-27T09:01:39.621028Z
type: task
title: The software move never overrules a product's decision with an old discard rule
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2733
sprint: shmmcvn
assignee: steve
priority: high
task_status: todo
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