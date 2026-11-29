---
id: 01M8KY65VAP6Y1RCSG0B3XJQ52
created: 2026-11-29T15:18:43.818603Z
updated: 2026-11-29T16:17:37.935117Z
type: task
title: 'Discovered items read as sightings: "In Inventory as AST-71" instead of "Attached" and "Beneath", "Seen by" on the asset, and "Add to Inventory"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2275
sprint: srsrrbg
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent**: wording and layout only. Discovery, attaching and matching don't change. If the state's name is part of the API's text rather than only the screen, keep the API value and change only what people read. Steve chose this on 29 Nov.

## Why
On the Discovered tab, mpwxautomate.moneypenny.local reads "Attached", "Beneath AST-71 mpwxautomate.moneypenny.local". It looks attached to itself.

The two records are different things:
- the discovered entry is what one source told Compass;
- the technology asset is what we govern.

The split matters because:
- several sources can see one machine (agent, AD, Azure);
- one sighting can feed two assets (a shared load balancer);
- an asset can be added by hand with no source at all.

But the screen presents the entry as a second thing rather than a sighting.

## What people see
| Where | Now | After |
|---|---|---|
| Discovered tab, the state filter and pill | Attached | **In Inventory** |
| Its column on that view | Beneath | **In Inventory as** (AST-71 mpwxautomate…, a list where there are several) |
| A discovered entry's details window | Beneath AST-71 … | **In Inventory as** AST-71 … |
| A technology asset's page, the section listing its discovered resources | Discovered resources | **Seen by**: one line per source, e.g. "Server agent · mpwxautomate.moneypenny.local · last seen 11:22", "Active Directory · MPWXAUTOMATE", "Azure · vm-…" |
| The button that makes an asset from an entry awaiting a decision (and its window's title) | Make asset | **Add to Inventory** |
| The opposite action | Detach | **Take out of Inventory**, saying the asset stays and only stops being updated from this source |

- Everywhere else that names the state, it reads "In Inventory": the counts, filters, the Inventory summary, Polaris's tool descriptions and answers, and the help text.
- "Awaiting a decision", "Discarded" and "Gone since …" stay as they are.
- Polaris's own words follow the screen: "in Inventory as AST-71", "seen by the server agent".

## Notes (technical)
- Discovered register (`DiscoveredRegister.tsx`: the column label and the details "Beneath"), the asset page's discovered-resources card, the make-asset window, and the detach confirmation.
- Inventory MCP tool descriptions and returned labels ("state": "Attached" → "In Inventory"; "attached_to" stays as the field name).
- Browser smoke and screen-conventions tests that pin the old words; the e2e README.

**Done when:** on staging, the Discovered tab's state reads In Inventory with an "In Inventory as" column; mpwxautomate's details read "In Inventory as AST-71"; AST-71's page lists "Seen by: Server agent · mpwxautomate.moneypenny.local"; an entry awaiting a decision offers "Add to Inventory"; Polaris says "in Inventory as".