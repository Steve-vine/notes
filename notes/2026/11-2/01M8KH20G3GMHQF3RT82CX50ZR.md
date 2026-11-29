---
id: 01M8KH20G3GMHQF3RT82CX50ZR
created: 2026-11-29T11:29:15.779744Z
updated: 2026-11-29T21:11:21.912043Z
type: task
title: 'The production setup guide spells out the Cloudflare side for the agent address: the account IP list (not a Zero Trust list), the block rule on Security rules, and no challenges on that hostname'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2272
sprint: srsrrbg
comments:
- id: 01M8M2QH1VKXYSW44S1HEKXW2N
  author: Steve Vine
  at: 2026-11-29T16:38:06.65158Z
  text: |-
    Built: PR #2276, merged to main (ea0cb922f). The production guide's Cloudflare step now matches what we did on staging with your Windows server:
    - **The route:** where to add the public hostname on the tunnel.
    - **The address list:** the account's IP list (Settings ▸ Configurations ▸ Lists, type IP, the servers' public addresses), with a warning that a Zero Trust list won't work.
    - **The block rule:** on the zone's Security rules page, with the exact expression and the builder's wording.
    - **No challenges:** keep them off the hostname, including what to do on a Free plan.
    - **Proving it:** how to check it works.
    - **Two new paragraphs:** add each accepted server to Inventory so company-wide matching includes it; and adding a server later means adding its address in both places, Cloudflare and Compass.
- id: 01M8MJBW1RS3D547H6746JMPZC
  author: Steve Vine
  at: 2026-11-29T21:11:21.911807Z
  text: |-
    **Passed** (pre-UAT, 29 Nov)

    What I checked: step 2 of the production setup guide as it stands on main today, against the task's list.
    - The IP list: made as the account's list (Settings ▸ Configurations ▸ Lists ▸ Create new list, type IP), named in lowercase with underscores (compass_agent_servers), a description per address, the servers' public addresses, and a clear warning that Zero Trust's lists won't work.
    - The rule: on the zone's Security rules page, Create rule ▸ Custom rules, first in order, the exact expression, Block, and the builder's wording ("IP Source Address", "is not in list").
    - No challenges: Browser Integrity Check off with a Configuration Rule; a Skip for Super Bot Fight Mode on paid plans; what to do on a Free plan.
    - Two layers: step 3 says to put the same list in Compass's Allowed addresses, and a closing paragraph says a new server means adding its address in both places.
    - Prove it: a refused address gets Cloudflare's "Sorry, you have been blocked" (403); a listed server's first check-in shows within five minutes.
    - Then: step 4 says to add each accepted server to Inventory.

    The server agent's own Overview tab on staging gives the same steps in short. Small thing only: step 4 says "make it a technology asset", where the screen now says "Add to Inventory". Not worth a task.

    Nothing to look at on screen for this one beyond the Overview, which is covered under COM-2276.
assignee: steve
label:
- chore
priority: medium
task_status: review
---
**Independent** (documentation only). Follows COM-2208. Learnt on 29 Nov, putting Steve's real Windows test server on staging through a Cloudflare Tunnel.

## What changes in `scripts/infra/production/README.md`, step 2
- **The IP list:** create it as the **account's** IP list (account Settings ▸ Configurations ▸ Lists ▸ Create new list, content type IP). Name it with lowercase letters, numbers and underscores (e.g. `compass_agent_servers`), with a description per address. **Not** Zero Trust's Reusable components ▸ Lists: WAF rules can't use those.
- **The rule:** on the zone's **Security rules** page, Create rule ▸ Custom rules: `(http.host eq "agent.moneypenny.uk" and not ip.src in $compass_agent_servers)` → **Block**, first in order. In the builder this is field IP Source Address, operator "is not in list". `ip.src` is the server's real address through the tunnel.
- **No challenges:** osquery can't answer a challenge page. Keep Browser Integrity Check and bot challenges off that hostname (a Configuration Rule, or a Skip for Super Bot Fight Mode on paid plans). On a Free plan, Bot Fight Mode can't be skipped per hostname.
- **Two layers:** the same addresses go into Compass's Allowed addresses (Admin ▸ Integrations ▸ Server agent, install-wide). Adding a server means adding its address in both places.
- **Prove it:** from an address not on the list, Cloudflare answers "Sorry, you have been blocked" (403). The server's first check-in shows on the Server agent card's Health within five minutes.
- **Then:** make an accepted server a technology asset, so company-wide matching (exposure, Version match vulnerabilities) includes it.

**Done when:** the guide's step 2 reads as above, checked against what was done on staging.