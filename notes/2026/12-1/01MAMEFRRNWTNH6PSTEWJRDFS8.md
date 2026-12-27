---
id: 01MAMEFRRNWTNH6PSTEWJRDFS8
created: 2026-12-24T16:34:58.965147Z
updated: 2026-12-27T09:48:59.946169Z
type: task
title: 'Polaris can add and remove value rules and save transient rules: Inventory splits into two Copilot areas to make room'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2715
sprint: shmmcvn
comments:
- id: 01MAMF9RQ4PZYKH7T86717J8T7
  author: Steve Vine
  at: 2026-12-24T16:49:10.884779Z
  text: 'Added 24 Dec 17:00: on production, Polaris''s "propose transient rules" (no tag) times out. Compass proposes at once, then previews each proposed rule one after another, about 40 s each, which runs past Polaris''s one-minute limit. A single preview finishes in time. Done when also: proposing answers well within the limit, and each proposal still says what saving it would do.'
- id: 01MAMHA44BD7JTJ6W75QHVWH0T
  author: Steve Vine
  at: 2026-12-24T17:24:19.723721Z
  text: |-
    Merged 24 Dec (#2703, c2fdd94c3). On staging next.

    - **New Discovery area:** Copilot address /api/mcp/discovery, 36 tools. It covers Discovered, discovery rules, transient rules and connections; 27 tools moved there and kept their names. Inventory went from 128 tools to 101. The all-areas address is unchanged. A moved tool called at the Inventory address is refused, naming the Discovery address. The Connect page's Copilot card and the admin guide say Inventory now has two agents. ADR 0144 has an amendment note.
    - **New Polaris tools:** list, preview, add and remove value rules, and save and remove transient rules. Each asks the person first and needs the same rights as the screen.
    - **Fixed:** proposing transient rules no longer times out. Each proposal now carries a quick summary of what saving it would do, and the time no longer grows with the number of proposals. What it can't say is which asset a record cites (an incident, for example) and so would be kept; previewing the rule shows that, in about 40 s.
    - **When released:** Copilot users who used discovery through the Inventory agent need to add a Discovery agent.
- id: 01MAMK3NX2KFCD4P8NQKXZAV43
  author: Steve Vine
  at: 2026-12-24T17:55:45.698428Z
  text: |-
    Pre-UAT: staging c2fdd94c3, E2E Test Company, as E2E Admin A, 24 Dec 17:58.

    **Passed:**
    - Connect Polaris ▸ Microsoft 365 Copilot shows "Inventory has two agents: Inventory for … and Discovery for the Discovered tab …".
    - The area list has Discovery at …/api/mcp/discovery. The address answers and asks for sign-in.
    - The value-rule screens and API work with the new tools in place (see COM-2714's pass).

    **Couldn't check:**
    - *Calling the new Polaris tools* (value rules, save and remove transient rule). My staging Polaris connection still has the tool list from before; Steve, reconnecting Compass-staging in claude.ai would refresh it.
    - *Quick transient proposals.* Staging has no machines that come and go, so there are no proposals: both companies answer an empty list in about 20 ms. I'll confirm on production after the release, where proposing used to time out with 81 Karpenter nodes.

    Screenshot: ~/compass-uat/sprint-144/COM-2715/
- id: 01MAMWY6NQ2A15F2GV1RANWJH4
  author: Steve Vine
  at: 2026-12-24T20:47:32.023096Z
  text: |-
    Confirmed on production v0.58.0, Moneypenny, 24 Dec ~20:50:
    - Polaris saved the Karpenter transient rule: tag karpenter.sh/nodepool, standing under the cluster named by aws:eks:cluster-name. It holds 16 machines (10 env-production-uk-pri, 5 env-production-us-pri, 1 mgnt-production-uk-pri). 65 gone nodes were removed; nothing was folded in.
    - Proposing with no tag now answers in seconds, with Rule 1 listed and nine further proposals. This used to time out.
assignee: steve
label: null
priority: high
task_status: done
---
Found 24 Dec while setting up production (steps 3 and 6). ADR 0202 §7 promised Polaris "ownership rules, with a preview". COM-2665 left them out because the Inventory area was at Copilot Studio's 128-tool limit (ADR 0144), and nothing followed. Transient rules (COM-2683) were cut down to a single propose/preview tool for the same reason, so saving them is screen-only.

**Done when:**
- Inventory is split into two areas, each with its own assistant address and Copilot agent, both under 128 tools. Inventory keeps assets, software, data, services and devices. A new **Discovery** area takes Discovered, discovery rules, transient rules, value rules and connections. The all-areas address is unchanged. Copilot users are told which agent to add, and the area list and instructions name the new area.
- Polaris can list value rules (with values set and held), preview one (what it would set, from what to what, and what a person's edit holds), add one and remove one, with the same rights as the screen. Adding always previews first, and the person agrees before it saves.
- Polaris can save and remove a transient rule it has proposed or previewed, after the person agrees.
- The area-limit test passes; the tools are tested against real Postgres.