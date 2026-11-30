---
id: 01M8KYTST9Q95R9WAGWASV3PCH
created: 2026-11-29T15:29:59.625198Z
updated: 2026-11-30T12:54:27.577179Z
type: task
title: 'The server agent is a Core integration with its own tile: Overview, Configure, Status and the company''s part, like AWS, Azure and Active Directory, instead of a link at the top of the Core tab'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2276
sprint: srsrrbg
comments:
- id: 01M8M45JNT7ZAQ7WZMKJXCHDHG
  author: Steve Vine
  at: 2026-11-29T17:03:15.642585Z
  text: |-
    Built: PR #2280, merged to main (79c5ae459). It goes to staging with the sprint's deploy. It turned out to need a small API change (each tile now carries its one-line summary), so it joined the chain. There's no database change.

    What people now see:
    - **The tile:** a Server agent tile on Admin ▸ Integrations ▸ Core, under Read only, between Google Cloud and the email tiles, with a plain server icon.
      - It reads Not set up until an agent address is configured, then Connected.
      - It reads **Needs attention** when no server has reached the agent address for 24 hours while servers are joined, or when 50 or more requests were refused in a day.
      - Its line reads e.g. "3 servers reporting · 1 waiting to join", plus "· N not reporting" when a server has been quiet for a day.
    - **The page:**
      - **Overview:** what the agent reads and never does, the supported osquery version, and five setup steps in order, including the production Cloudflare route, the account IP list and no challenges.
      - **Configure:** agent address, Allowed addresses, certificate authority.
      - **Status:** last request, server counts, and refusals by reason.
      - **For a company:** today's company card, unchanged.
    - **The old link** at the top right is gone, and the old address still opens the tile's page.

    Different from the task:
    - **Inventory admins** can now read the install-wide setup (Configure, read-only), where before they couldn't see it at all. Every change still needs the right to manage integrations.
    - **No Features tab:** there's nothing to switch install-wide, since each company switches its own agent on.
    - The tiles' word is "Connected", where the task said "Set up".

    For you to look at on staging: whether 50 refusals a day is the right point for Needs attention.

    Tests: the tile's state, line, counts and both problems; an Inventory admin reading the setup but refused on changes; the old address opening the tile; the Browser smoke now walks the tile.
- id: 01M8MJCAT3TMGTPE1F2HGK7YF0
  author: Steve Vine
  at: 2026-11-29T21:11:37.027519Z
  text: |-
    **Passed** (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company)

    What I did and saw:
    - Admin ▸ Integrations ▸ Core: a **Server agent** tile under "Read only", between Azure and endoflife.date, with a server icon. It reads **Connected** and "3 servers reporting" (no one waiting, none quiet, so no extra parts on the line). The task said "Set up"; the tiles' word is Connected, as the Built comment says.
    - The top-right "Server agent" link is gone from the Integrations page (Collection and Core tabs both checked).
    - Clicking the tile opens the server agent's page with four tabs:
      - **Overview:** what Compass reads, "Nothing. Compass only reads.", osquery 5.24.1, and the setup steps in order, including the Cloudflare route, the account IP list (not a Zero Trust list) and no challenges.
      - **Configure:** the agent address (https://agent.citops.net), the Allowed addresses list (three entries) with Allow, and the certificate authority.
      - **Status:** "Nothing needs attention", last request 20:53, 3 reporting, 0 waiting, 0 not reporting, 0 out of date, and refusals in the last 24 hours by reason (1 from an address that isn't allowed).
      - **For a company:** E2E Test Company's joining code, install scripts, fix days, allowed administrators, and the Reporting servers list with Read now.
    - The old address /admin/integrations/server-agent opens the same page (it lands on the Overview tab).

    For you: whether 50 refusals a day is the right point for "Needs attention" (the Built comment's question). Today there was 1.

    Screenshots: ~/compass-uat/133/COM-2276/ (core-tile, old-address-overview, configure, status, for-a-company).
- id: 01M8P8AQFS61KYC4HC8MHCE59R
  author: Steve Vine
  at: 2026-11-30T12:54:27.576931Z
  text: 'Steve (30 Nov): 50 refused requests a day is the right point for "Needs attention". No change.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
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