---
id: 01M8T58Y2SS8ZNX8AGKKTJ6JY6
created: 2026-12-02T01:18:00.793886Z
updated: 2026-12-02T01:18:14.559755Z
type: task
title: '"Take out of Inventory" on a resource a Collection feed found deletes it instead of sending it back to awaiting a decision'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2360
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Independent**. Found in sprint 136's pre-UAT on staging (958a8994e), 2 Dec, as E2E Admin A in E2E Test Company. Not caused by the sprint.

## What happens
On Inventory ▸ Discovered ▸ Resources, attach sightings from a Collection feed (here the CRM accounts ada.lovelace@e2e.example and grace.hopper@e2e.example, from "E2E test CRM database (read, UAT 132)") to a technology asset (AST-62). On the asset's **Seen by** card, press **Take … out of Inventory**. The dialog says the resource "goes back to awaiting a decision on the Discovered tab", but both **vanish**: they're in no list (awaiting, In Inventory, discarded) and their page returns 404. They probably reappear at the feed's next run.

## Cause (for the PR)
`app/backend/src/compass_api/core/discovery/review.py` `detach()` deletes the sighting when `resource.connection_id is None`, which was meant for hand-made sightings with no connection. Collection-feed sightings also have no `connection_id` (they come from a Collection integration's feed), though the feed still reads them.

## What should happen
Taking a Collection-feed resource out of Inventory sends it back to **Awaiting a decision**, exactly as for a cloud or agent resource, and the dialog stays true. Only a resource nothing reads any more may go for good, and the dialog then says so.

**Done when:** a test covers detaching a Collection-feed sighting (back to awaiting, page still opens) and a truly orphaned one; on staging, attaching and then taking out a CRM-feed sighting leaves it under Awaiting a decision.