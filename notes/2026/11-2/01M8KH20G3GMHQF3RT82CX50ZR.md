---
id: 01M8KH20G3GMHQF3RT82CX50ZR
created: 2026-11-29T11:29:15.779744Z
updated: 2026-11-29T16:13:27.043666Z
type: task
title: 'The production setup guide spells out the Cloudflare side for the agent address: the account IP list (not a Zero Trust list), the block rule on Security rules, and no challenges on that hostname'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2272
sprint: srsrrbg
assignee: steve
label:
- chore
priority: medium
task_status: active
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