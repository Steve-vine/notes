---
id: 01MB8F9ZKHE2GQZQ308WEZ43MA
created: 2027-01-01T11:14:06.577891Z
updated: 2027-01-01T11:40:12.013339Z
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
- So nothing says Products has work waiting until you open it. When reported: 1 title to map, 11 versions to read and 0 waiting for approval (9 versions to read since the Python rules were changed the same day).

## Fix
1. **Products** button: a count of everything waiting there: To map + Versions to read + Waiting for approval.
2. **Discovered** tab pill: Resources + Products. Hover: "64 resources awaiting a decision", "10 to sort out in Products", one per line.
3. Both show no number when nothing is waiting, as now.
4. **The count leaves out only what someone has accepted as not known** (Steve, 1 Jan 2027; the "Accept as not known" task in this sprint). Nothing is left out automatically: an entry no rule can read counts until it's accepted. The Accepted view's own number is never part of either count.
5. The counts ignore any search typed in Products. They go down as soon as something is mapped, read, approved or accepted.
6. They come from the server as plain counts: the tab pill shows on every Inventory page, so it must not load the whole queue.
7. Who sees the Products part follows who can open Products.

Overview's "Discovered awaiting" panel isn't changed: ask Steve when he gets to it.

## Done when
- Products' number equals To map, Versions to read and Waiting for approval added together, and the tab's equals its two buttons'.
- Accepting an entry as not known takes it out of both.
- Inventory opens as quickly as now.

After COM-2808 and COM-2809 (what's listed in Versions to read), and with "Accept as not known". On the chain: an API change, no migration. Not started: waiting for Steve.