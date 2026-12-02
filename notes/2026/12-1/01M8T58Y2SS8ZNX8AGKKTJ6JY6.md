---
id: 01M8T58Y2SS8ZNX8AGKKTJ6JY6
created: 2026-12-02T01:18:00.793886Z
updated: 2026-12-02T02:05:39.341291Z
type: task
title: '"Take out of Inventory" on a resource a Collection feed found deletes it instead of sending it back to awaiting a decision'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2360
sprint: s5b5ggc
comments:
- id: 01M8T800AY7D3XMN8Q3TNGZFDZ
  author: Steve Vine
  at: 2026-12-02T02:05:33.918026Z
  text: |-
    Built and merged: PR #2371 (f452558db on main). No migration, no API change.

    What people now see:
    - Taking a resource a Collection feed found out of Inventory, from the asset's **Seen by** card, sends it back to **Awaiting a decision**, like a cloud or agent resource. Its page still opens. This holds while the feed is switched off too; switching it back on carries on reading it.
    - A resource goes for good only when nothing reads it any more: its connection removed, or for a feed's resource its Collection account or integration removed, or no Inventory feed carrying it (the feed deleted).
    - The **No longer read** badge follows the same rule, so a resource whose feed was deleted now shows it.
    - The dialog says what will actually happen, one of:
      - "It goes back to awaiting a decision on the Discovered tab."
      - "It stays in Inventory as part of AST-9 …" (when it also serves another asset)
      - "It has gone from its source…", "it leaves Compass for good."
      - "Nothing reads it any more…", "it leaves Compass for good."

    Decisions:
    - A switched-off feed still counts as reading the resource, because it keeps everything and resumes.
    - Resources are matched to feeds by the feed's source key only, so no service is ever named (ADR 0147 §9).
    - One shared rule drives both the take-out and the badge, so the screen and the outcome always agree.

    Tests cover a live feed (back to awaiting, page opens), a switched-off feed (back to awaiting), and a deleted feed ("No longer read", then removed). Staging check after the redeploy.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent**. Found in sprint 136's pre-UAT on staging (958a8994e), 2 Dec, as E2E Admin A in E2E Test Company. Not caused by the sprint.

## What happens
On Inventory ▸ Discovered ▸ Resources, attach sightings from a Collection feed (here the CRM accounts ada.lovelace@e2e.example and grace.hopper@e2e.example, from "E2E test CRM database (read, UAT 132)") to a technology asset (AST-62). On the asset's **Seen by** card, press **Take … out of Inventory**. The dialog says the resource "goes back to awaiting a decision on the Discovered tab", but both **vanish**: they're in no list (awaiting, In Inventory, discarded) and their page returns 404. They probably reappear at the feed's next run.

## Cause (for the PR)
`app/backend/src/compass_api/core/discovery/review.py` `detach()` deletes the sighting when `resource.connection_id is None`, which was meant for hand-made sightings with no connection. Collection-feed sightings also have no `connection_id` (they come from a Collection integration's feed), though the feed still reads them.

## What should happen
Taking a Collection-feed resource out of Inventory sends it back to **Awaiting a decision**, exactly as for a cloud or agent resource, and the dialog stays true. Only a resource nothing reads any more may go for good, and the dialog then says so.

**Done when:** a test covers detaching a Collection-feed sighting (back to awaiting, page still opens) and a truly orphaned one; on staging, attaching and then taking out a CRM-feed sighting leaves it under Awaiting a decision.