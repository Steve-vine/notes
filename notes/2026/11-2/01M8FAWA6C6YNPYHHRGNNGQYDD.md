---
id: 01M8FAWA6C6YNPYHHRGNNGQYDD
created: 2026-11-27T20:24:19.916627Z
updated: 2026-11-29T11:28:38.216805Z
type: task
title: 'Staging test rig and the production setup guide: an osquery agent in a container reporting to staging for the E2E Test Company, and the steps to publish the agent door in production'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2208
sprint: smfrbak
blocked_by:
- 01M8FAT451SNMBHNVNB32AHC0P
comments:
- id: 01M8FWTEYW0TM7B3GJC90W3XHB
  author: Steve Vine
  at: 2026-11-28T01:37:53.628768Z
  text: |-
    Built: PR #2218, merged to main (it goes to staging with the sprint's deploy).

    What's there:
    - Staging publishes the agent address at agent.citops.net, with its own certificate. No public DNS record is needed: the test servers reach it from inside the cluster.
    - Two test servers for the E2E Test Company, an Ubuntu 24.04 and a Rocky Linux 9 container, kept apart from the app (scripts/infra/server-agent-test.yaml, applied by hand, never in production). Each runs the company's real Linux install script, which downloads osquery from the agent address, checks it, installs it and joins. They run as root because installing a package is the point, with privilege escalation off.
    - The browser tests open Admin ▸ Integrations ▸ Server agent.
    - The production guide (scripts/infra/production/README.md): the setting for the agent address, the Cloudflare Tunnel route and a rule that blocks everything but your servers' fixed addresses, the allowed addresses in Compass, and an Automox worklet (paste the company's script as the fix; the check looks for osquery 5.24.1 running).

    For you to do in production: the four steps in that guide. Staging I set up myself at the sprint's deploy (allow the pod network, switch the agent on for the E2E Test Company, load its script, start the two servers).
- id: 01M8HQQ2FKAAQBK2R6C515K5H0
  author: Steve Vine
  at: 2026-11-28T18:47:08.531029Z
  text: |-
    Pre-UAT (28 Nov, staging, as E2E Admin A): **Passed**.

    - The rig (scripts/infra/server-agent-test.yaml) runs two osquery 5.24.1 servers, srv-rig-ubuntu (Ubuntu 24.04) and srv-rig-rocky (Rocky Linux 9.9). They joined with the E2E Test Company's Linux install script and have reported through https://agent.citops.net since 09:40.
    - The agent address has its own certificate, and 10.42.0.0/24 is on the allowed list.
    - Both are technology assets: AST-69, and AST-70 srv-rig-rocky.
    - The rig found two real defects, both fixed forward: COM-2238 (two servers sharing a hardware ID were merged) and COM-2244 (Rocky's release line wasn't read).

    The production setup guide is in the PR (#2218): DNS, Cloudflare, allowed addresses, and pushing the script with Automox. It was read, not run.
- id: 01M8KH0VT8YSAAR8DS808SBA65
  author: Steve Vine
  at: 2026-11-29T11:28:38.216602Z
  text: |-
    Follow-up (29 Nov): **the production route is proven on staging with a real server.**

    Steve's Windows test server, mpwxautomate (Windows Server 2019, outside the cluster), reports through:
    - a Cloudflare Tunnel public hostname, agent.citops.net, on the staging host's existing tunnel;
    - a WAF custom rule: block where `ip.src` is not in an account IP list.

    What I saw:
    - From an address not on the list, Cloudflare answers "Sorry, you have been blocked" (403) and nothing reaches the cluster.
    - The server's address was added to both the Cloudflare list and Compass's Allowed addresses. It then downloaded osquery from the door, joined, waited ("Not found in the directory") and was accepted, and has checked in every five minutes since 10:47.
    - Compass judges it by its real public address through the tunnel, as the guide says.

    Lessons for the guide, which only says "block where the client IP is not in the list":
    - The IP list must be the account's own list (account Settings ▸ Configurations ▸ Lists, type IP), not a Zero Trust list. WAF rules can't use Zero Trust lists.
    - The rule lives on the zone's **Security rules** page.
    - A challenge page would stop osquery checking in. This one wasn't challenged, but the guide should say to keep bot challenges off that hostname.

    I'll put those three points into the production guide when sprint 133 starts.
assignee: steve
label:
- chore
priority: medium
task_status: done
---
**Independent** (staging values, test rig, docs; no migration or API). ADR 0187 Consequences. After COM-2204 (needs the install script).

## What it gives
- **On staging**, the agent door is switched on (g5's internal address is enough; it needn't be public) and one or two **Linux containers running osquery**, installed by the Linux install script from the E2E Test Company's setup page, report to it. One is named after a server the directory finds for the E2E Test Company (so it joins by itself), one isn't (so it waits to join). Nothing in any other company.
- The **Browser smoke** covers the new screens (Admin ▸ Integrations ▸ Server agent; Servers from the agent; a server's Patch level and Configuration) for the test accounts that can see them.
- **A setup guide** (in `scripts/infra/production/` or the chart README, wherever the Vendor Portal's lives) for publishing the agent door in production:
  1. the chart values (`config.agentPublicUrl`, `agent.ingress.*`, `agent.trustedProxyHeader`, trusted proxy ranges);
  2. a **Cloudflare Tunnel** route for the agent host to the cluster (as for `vendor-portal.moneypenny.uk`), and a **Cloudflare rule** that allows only the servers' fixed IP addresses on that host;
  3. the allowed addresses in Compass;
  4. an **Automox worklet** example: the company's Windows script, copied from Compass's setup page and pasted into the worklet (servers can't reach main Compass, only the agent door); the same worklet re-run upgrades.
- Steve applies the production steps (production values live in devops.infrastructure.aws, which I don't push to).

## Notes (technical)
- The rig as a small Deployment in the staging overlay (`values-staging.yaml` / staging manifests), pinned osquery image built from the official package, bootstrapped by the rendered Linux script against the staging agent host; the joining code from a staging Secret seeded for the E2E Test Company.
- The containers' "installed packages" are the test data for COM-2205's Done when (remove a package, Read now).

**Done when:** after the sprint's deploy, the rig's servers appear under Servers from the agent for the E2E Test Company (one reporting, one waiting), the Browser smoke is green with the new screens, and the guide is merged.