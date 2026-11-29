---
id: 01M8KYTST9Q95R9WAGWASV3PCH
created: 2026-11-29T15:29:59.625198Z
updated: 2026-11-29T16:12:26.438797Z
type: task
title: 'The server agent is a Core integration with its own tile: Overview, Configure, Status and the company''s part, like AWS, Azure and Active Directory, instead of a link at the top of the Core tab'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2276
sprint: srsrrbg
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent**, unless the Core tile list needs an API change, in which case it joins the end of the chain. Steve asked on 29 Nov. Follows COM-2203 / COM-2204.

## Why
On Admin ▸ Integrations ▸ Core, the server agent is only a "Server agent" link at the top right. Every other core source has a tile with its state, and a page with the same tabs (AWS, Azure, GCP, Active Directory, Microsoft 365…). The server agent is a source of the same standing, so it should look and behave like one.

## What people see
- **The tile:** a **Server agent** tile on the Core tab, in the Inventory/discovery group beside the clouds and Active Directory, with:
  - a logo (osquery's, or a plain server icon if the logo can't be used);
  - its state in the tiles' usual words: Not set up (no agent address configured), Set up, or a problem (no request for 24 hours while servers are joined, or refusals mounting);
  - a one-line summary, e.g. "3 servers reporting · 1 waiting to join".
  It obeys the tab's show/hide choices like the others.
- **The page:** opening the tile gives the integrations' standard page:
  - **Overview:** what the agent does and doesn't do (reads inventory, patch level and configuration checks; never acts on a server; scripts never go through it), the osquery version this release supports, and the setup steps in order, including the Cloudflare route and rule for production (COM-2272).
  - **Configure:** what the install controls: the agent address (shown, set in the install's settings), **Allowed addresses**, and the certificate authority.
  - **Status:** health: the last request, refusals in the last 24 hours by reason, and servers reporting, waiting, not reporting and out of date.
  - **For a company:** the company chosen at the top: switch on, joining code, install scripts, Waiting to join, Reporting, the allowed local administrators, and the fix days. This is today's company card, unchanged.
- **The old link goes**, and the old address `/admin/integrations/server-agent` opens the tile's page, so bookmarks and the production guide's wording still work.
- **Who can see what:** as today. Whoever manages integrations sees everything. An Inventory admin sees the tile and the company part, and Configure read-only.

## Notes (technical)
- Reuse the Core tile pattern (`IntegrationPage` with its Overview / Configure / Status / company tabs, as AWS and Active Directory do). Move `ServerAgentPage`'s sections into Configure and Status, and `ServerAgentCompanyCard` into the company tab.
- The tile's state and summary come from where the other tiles' do. If the tiles list is served by the API, add the server agent there.
- Browser smoke and its e2e journey: the server agent screen is now reached from the tile.

**Done when:** on staging, the Core tab shows a Server agent tile reading Set up with "3 servers reporting"; its page has Overview, Configure (allowed addresses), Status (health) and the E2E Test Company's part; the old address still opens it; and the top-right link is gone.