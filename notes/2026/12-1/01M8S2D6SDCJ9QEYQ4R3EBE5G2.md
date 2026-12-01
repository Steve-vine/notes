---
id: 01M8S2D6SDCJ9QEYQ4R3EBE5G2
created: 2026-12-01T15:08:40.621727Z
updated: 2026-12-01T15:08:51.818056Z
type: task
title: 'Two pick boxes briefly show the wrong name for what''s chosen: the Access Graph''s starting point (a long ID while the graph loads) and the Security Feed''s Vendor and Product filters (a lowercase code)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2348
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: low
task_status: backlog
---
**Independent** (screen only). Steve, 1 Dec, testing production. Found by the pick-box sweep that followed COM-2345, from reading the code. Cosmetic: nothing wrong is saved or shown in the results.

## What happens
1. **Access ▸ Graph ▸ the starting-point box.** While a graph is loading, the box shows the chosen person's or group's long ID instead of their name. That happens after picking someone, when the page opens from a link, and on each change of Up/Down/Both, depth or company that isn't already loaded. If the graph fails to load, the ID stays.
2. **Security Feed ▸ Feed ▸ Vendor and Product filters.** For about a quarter of a second after a pick, and whenever the filter comes from a link or a refresh, the pill shows a lowercase code such as "microsoft · windows server 2019" instead of "Microsoft · Windows Server 2019".

## What people should see
Both boxes show the proper name from the moment something is chosen, including when the page is opened from a link.

## Technical (for the PR)
- `access/AccessGraphPage.tsx` around :287: the Current option is labelled `graph?.root.name ?? root`. Keep the label the option had when picked, or the previous root's name. On a link, resolve the root's name by ID rather than waiting for the graph.
- `securityFeed/feed/FeedTab.tsx` around :629: an empty search is never run (two characters minimum), and the slug fallback in `data` overrides Mantine's remembered label. Remember the vocabulary label of each picked value, and on a link resolve it from the vocabulary.

**Done when:** on staging, as E2E Admin A in E2E Test Company: the Graph's starting-point box shows a name, never an ID, after a pick, on a link and while changing direction or depth; the Feed's Vendor and Product pills show proper names straight after a pick and when opened from a link; and vitests cover both.