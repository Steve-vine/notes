---
id: 01M8KY65VAP6Y1RCSG0B3XJQ52
created: 2026-11-29T15:18:43.818603Z
updated: 2026-11-29T21:11:43.228613Z
type: task
title: 'Discovered items read as sightings: "In Inventory as AST-71" instead of "Attached" and "Beneath", "Seen by" on the asset, and "Add to Inventory"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2275
sprint: srsrrbg
comments:
- id: 01M8M2WQJRK5AKRAERMC9YVRVE
  author: Steve Vine
  at: 2026-11-29T16:40:57.176014Z
  text: |-
    Built: PR #2279, merged to main (cea3b70a; goes to staging with the sprint's deploy).

    What people now see:
    - Discovered tab: the state chip reads "In Inventory", its column "In Inventory as" (AST-71 …, a list where there are several), and an entry's details window says "In Inventory as AST-71 …".
    - An entry awaiting a decision offers "Add to Inventory" ("Add to Inventory as one asset" for several), and the window that opens is titled "Add to Inventory".
    - A technology asset's page: the old Resources card is now "Seen by", with one line per source, e.g. "Server agent · mpwxautomate.moneypenny.local · last seen …", "Active Directory · MPWXAUTOMATE", "AWS · billing". What it is, where and its summary sit beneath each line.
    - The button on each line is "Take out of Inventory". It asks first, saying the asset stays in Inventory as it is and only stops being updated from that source, which goes back to awaiting a decision.
    - Polaris says "In Inventory" for the state (in its Discovered answers and on an asset's resources), takes "in_inventory" for the list, and calls the actions "Add to Inventory" and "Take out of Inventory". It is told to say "in Inventory as AST-71" and "seen by", never "attached" or "beneath".
    - "Awaiting a decision", "Discarded" and "Gone since …" are unchanged. Behind the scenes the stored state is still "attached"; only the words people read changed.

    Small additions beyond the table:
    - The asset card's "Add resource" button now reads "Add a source".
    - On the AWS, Azure, Google Cloud and directory connection cards, the removal text now says "Resources already in Inventory stay".
    - Vulnerabilities > Unmatched's "Attach in Inventory" now reads "Add to Inventory".
    - Taking a source out of Inventory used to happen at once; it now asks first.

    For Steve to look at: on staging, the Discovered tab's In Inventory view and mpwxautomate's details; AST-71's page "Seen by" card; Take out of Inventory's confirmation (Cancel it). COM-2277 makes the agent line read "last read <day>": a server known only through the agent never updates "last seen" after it joins.
- id: 01M8MJCGVW69S4BDF9K4S0QAH3
  author: Steve Vine
  at: 2026-11-29T21:11:43.228414Z
  text: |-
    **Passed** (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company)

    What I did and saw:
    - Inventory ▸ Discovered: the state chips read "Awaiting a decision 2 · In Inventory 3 · Discarded 0". Choosing **In Inventory** lists the three agent servers with an **In Inventory as** column: "AST-71 mpwxautomate.moneypenny.local", "AST-70 srv-rig-rocky", "AST-69 srv-rig-ubuntu".
    - mpwxautomate's details window ends "**In Inventory as** AST-71 mpwxautomate.moneypenny.local" (a link to the asset), then "Add to another asset".
    - AST-71's page has a **Seen by** card: "Server agent · mpwxautomate.moneypenny.local · last read 29 Nov 2026", with "Add a source" at the top and **Take out of Inventory** on the line.
    - Take out of Inventory asks first: "Take mpwxautomate.moneypenny.local out of Inventory? AST-71 … stays in Inventory, as it is. It just stops being updated from Server agent · mpwxautomate.moneypenny.local, which goes back to awaiting a decision on the Discovered tab." I pressed Cancel.
    - Polaris (through the staging connector, which acts as **your** account, not a test account): listing E2E Test Company's discovered servers "in Inventory" returns each with state "In Inventory" and "attached_to: AST-71 …".

    Couldn't try on staging: "Add to Inventory" on an agent server awaiting a decision. The two entries awaiting a decision in E2E Test Company are CRM accounts (not servers); the wording on them wasn't the subject here.

    Screenshots: ~/compass-uat/133/COM-2275/ (in-inventory-view, details-window, take-out-confirm, ast71-full).
assignee: steve
label:
- improvement
priority: medium
task_status: review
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