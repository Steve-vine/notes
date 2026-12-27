---
id: 01MAVYVP3XECWDAVD2RQ7632S1
created: 2026-12-27T14:35:47.70958Z
updated: 2026-12-27T16:56:54.596868Z
type: task
title: The software move carries a Software entry's Security Feed link once, never again after a person takes the name off
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2741
sprint: shmmcvn
comments:
- id: 01MAW0JF6DXVT6QVWQBPJ4HNPR
  author: Steve Vine
  at: 2026-12-27T15:05:42.861444Z
  text: |-
    PR #2732 (https://github.com/RootCause-IT/compass/pull/2732), set to auto-merge into main. It is independent: no migration and no API change.

    Fix: when someone takes a Security Feed name off a product, the move never puts it back. It reads the activity log, which already keeps every change to a product's names with the list before and after. So the names Steve took off on 27 Dec (SFT-16 microsoft:windows_10_1507, SFT-20 microsoft:windows_server_2003, SFT-199 oracle:mysql) count with no backfill. The old entry keeps its link; nothing is deleted. The dry run lists such a link as not carried: "not carried again: the Security Feed name … was taken off <product> on <date>, and a name taken off a product stays off. Add it on the product if it's wanted."

    Test: the move runs, a person takes a carried name off, then the dry run shows it not carried and the second real move leaves it off.

    After release, Moneypenny's dry run should carry none of those three links.
- id: 01MAW1SC8YAPESSR3QVG7DD3ZR
  author: Steve Vine
  at: 2026-12-27T15:26:57.822436Z
  text: 'PR #2732 merged to main as d1531d66c; every check passed. Not released yet.'
- id: 01MAW45HVJZ8361D67W0TVE9H4
  author: Steve Vine
  at: 2026-12-27T16:08:33.905896Z
  text: |-
    Pre-UAT on staging d1531d66c, E2E Test Company, 27 Dec ~16:15: **Passed**.
    - Steps: took microsoft:.net off Microsoft · .NET (Runtime), with a reason, then ran the Software move dry run.
    - Seen: both old links (SFT-31, SFT-32) said "not carried again: the Security Feed name microsoft:.net was taken off Microsoft · .NET (Runtime) on 27 Dec 2026, and a name taken off a product stays off. Add it on the product if it's wanted". Nothing would be carried.
    - Put the name back afterwards (now microsoft:.net, microsoft:.net_core).
    - After v0.64.0 on production: the Moneypenny dry run should carry none of the SFT-16, SFT-20 or SFT-199 links. The seven wrong names Steve approved for removal will also stay off.
- id: 01MAW6Y2J4NE59BBQQ6JZN3VRY
  author: Steve Vine
  at: 2026-12-27T16:56:54.596486Z
  text: |-
    Production, v0.64.0 (27 Dec): Passed. Moneypenny dry run shows SFT-16 (windows_10_1507), SFT-20 (windows_server_2003) and SFT-199 (oracle:mysql) as "not carried again … taken off … on 27 Dec 2026".

    I then took the seven wrong names Steve approved off their products:
    - nmap_project:nmap off Npcap
    - microsoft:remote_desktop off RDCM
    - microsoft:outlook off Office Web Components, now office_web_components
    - microsoft:sharepoint_online off SPO Management Shell
    - microsoft:office_365 off Hybrid Configuration Wizard
    - microsoft:active_directory off Intune Connector
    - microsoft:fabric off Self-hosted IR, now azure_data_factory

    A fresh dry run lists all seven (SFT-36, 45, 72, 120, 151, 154, 220) as "not carried again", none carried.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found 27 Dec 2026** on production (Moneypenny, v0.63.0).

**What happened.**
- The real Software move carried three confirmed Security Feed links from old Software entries onto products: SFT-16 `microsoft:windows_10_1507` and SFT-20 `microsoft:windows_server_2003` onto Windows Server, SFT-199 `oracle:mysql` onto MySQL Workbench. All three are wrong (Steve had removed the two Windows names from Windows Server that morning; `oracle:mysql` is MySQL Server's name).
- They were taken off straight after the move (security_feed_set_product_feed_names, Steve's decision).
- A dry run of the move **afterwards still lists the same three links as "carried"**: the old entries keep their links, so every later run of the move (it's run again once COM-2740 is released, and before COM-2682 retires the old rules) puts the names back.

**Fix.**
- A link the move has carried onto a product is recorded as carried (or taken off the old entry), so a later run doesn't carry it again. A name a person took off the product after it was carried stays off.
- The dry run says so for such a link ("carried on <date>; taken off the product since — not carried again").
- No code that names a product or service. Prefer no migration; if one is needed (to record that a link was carried), it's on the chain — say so.

**Done when**
- A test: run the move, take a carried name off the product, run the move again: the name stays off, and the dry run reports the link as already carried.
- On production after release, Moneypenny's dry run carries none of SFT-16, SFT-20 or SFT-199's links.
- Note in the PR whether it's independent or on the chain.