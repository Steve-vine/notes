---
id: 01MB8F9ZKHE2GQZQ308WEZ43MA
created: 2027-01-01T11:14:06.577891Z
updated: 2027-01-01T11:14:10.019275Z
type: task
title: 'Inventory ▸ Discovered: the tab and its Products button count what''s waiting in Products, not only resources'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2807
sprint: svc4rgm
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "Under discovered, there are 64 resources shown on the tab pill but no products, in the products tab there is 1 to map and 11 versions to read."

## What's wrong
- The **Discovered** tab's pill (64) counts only resources awaiting a decision.
- Inside it, the **Resources** button says 64; the **Products** button has no number at all.
- So nothing says Products has work waiting until you open it: on production, 1 title to map, 11 versions to read and 0 waiting for approval.

## Fix
1. **Products** button: a count of everything waiting there: To map + Versions to read + Waiting for approval (12 today).
2. **Discovered** tab pill: Resources + Products (76 today). Hover: "64 resources awaiting a decision", "12 to sort out in Products", one per line.
3. Both show no number when nothing is waiting, as now.
4. The counts ignore any search typed in Products. They go down as soon as something is mapped, read or approved.
5. They come from the server as plain counts: the tab pill shows on every Inventory page, so it must not load the whole queue.
6. Who sees the Products part follows who can open Products.

Overview's "Discovered awaiting" panel isn't changed: ask Steve when he gets to it.

## Done when
- Products' number equals its three views' numbers added together, and the tab's equals its two buttons'.
- Inventory opens as quickly as now.

## Worth knowing
Some of the 11 can't be cleared by reading a version: five products' Mac versions arrive as "n/a", and two are advisories whose own range is back to front. Left as they are, the number never reaches 0. Tell Steve what they are when this is built, and ask whether those should count.

On the chain: an API change, no migration. Not started: waiting for Steve.