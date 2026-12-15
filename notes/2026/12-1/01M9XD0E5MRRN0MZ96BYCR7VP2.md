---
id: 01M9XD0E5MRRN0MZ96BYCR7VP2
created: 2026-12-15T17:46:36.084926Z
updated: 2026-12-15T21:12:44.459432Z
type: task
title: 'Server agent: a server that reports its full name (mptestdb.moneypenny.local) is still listed as "without the agent" under its directory name, and new assets take the full name'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2564
sprint: szastez
comments:
- id: 01M9XJ0KVV6HFDE94YKG2ZE5WP
  author: Steve Vine
  at: 2026-12-15T19:14:04.79161Z
  text: |-
    Done — merged to main in PR #2552 (independent: no migration, no API change).

    What changes for people:
    - A server that joined by its full name (mptestdb.moneypenny.local) before the directory listed it, or that someone accepted by hand, now reports for the directory's entry (MPTESTDB) from its next read. What it said goes with it (answers, check exclusions, patch level, custom check results, findings, software), the directory's entry takes its place beneath its technology asset, its own entry goes, and the asset's activity says so.
    - Matching is by short name with case ignored. A server in another domain with the same short name is never matched. It never moves onto an entry that sits beneath a different asset, was discarded, or that another server already reports for: those stay for a person to decide.
    - "Without the agent" no longer lists the directory's entry for a server like this, and a server the directory lists twice in different cases (MPWXVEEAMBR) is listed once.
    - A server reporting on its own is named by its short name. Its full name is kept, and an asset made from it or attached to it gets the full name as an alias, so search still finds it.
    - An asset named with its server's full name gets a "Name" waiting update: "mpwxautomate.moneypenny.local → mpwxautomate", with Update or Discard. Update keeps the old name as an alias. Assets someone gave their own name aren't offered anything. Polaris can settle it too.

    Checked: 5 new integration tests (moving onto the directory's entry, never onto another asset's entry, the case-duplicate listing, the Name update and alias, cross-domain matching); the server agent, waiting update and Discovered suites (53 passed); unit suite 5841 passed; mypy, ruff, tsc, eslint, prettier clean; the asset page's vitest passed.

    For production: the 11 Moneypenny servers move by themselves at their next read once this is released. Nothing to do by hand.
- id: 01M9XRSWNBWPEDNGMH2AWT8T7Q
  author: Steve Vine
  at: 2026-12-15T21:12:44.459099Z
  text: |-
    Pre-UAT: Couldn't check on staging. Staging 2df0f59e8, Browser smoke green.

    E2E Test Company's server agent shows three servers reporting: srv-rig-rocky, srv-rig-ubuntu, and mpwxautomate.moneypenny.local. That last one is a full-named test server, but it last checked in on 30 Nov, and E2E's directory doesn't list an MPWXAUTOMATE. Joining up happens at a server's next read, so nothing on staging can show it. "Without the agent" is empty for E2E. The 5 integration tests cover each Done-when point.

    What Steve should look at on production after the release, once each server has had a read (within a day):
    - Admin › Integrations › Server agent: "without the agent" lists only the servers really without it (12 on 15 Dec), with MPWXVEEAMBR once.
    - The 11 servers (MPTESTDB, MPWXAUTOMATE and the rest) show by their short name, against the directory's entry.
    - AST-168, 169, 170, 171 and 177 each offer "Name: mpwx….moneypenny.local → short name" as a waiting update. Update renames the asset and keeps the old name as an alias.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found checking production for Steve, 15 Dec 2026, after he put the agent on more servers.

## What's wrong
39 servers report through the agent. On Admin › Integrations › Server agent (and in Polaris), 24 directory servers are listed as having **no agent**. **11 of them do have it.** In each case the agent reports the server's full name and the directory has its short name, and Compass doesn't see they're the same server:

| Directory says no agent | Agent reports as | Asset |
|---|---|---|
| MPATLDC01 | MPATLDC01.moneypenny.local | AST-89 |
| MPTESTDB | mptestdb.moneypenny.local | AST-25 |
| MPWXAADC | mpwxaadc.moneypenny.local | AST-170 |
| MPWXAUTOMATE | mpwxautomate.moneypenny.local | AST-168 |
| MPWXEXCHANGE | mpwxexchange.moneypenny.local | AST-177 |
| MPWXHOPON1 | MPWXHopOn1.moneypenny.local | AST-119 |
| MPWXHVHOST3 | mpwxhvhost3.moneypenny.local | AST-3 |
| MPWXPRINT | MPWXPrint.moneypenny.local | AST-142 |
| MPWXSCRIPT | MPWXSCRIPT.moneypenny.local | AST-171 |
| MPWXUNIPRINT | MPWXUNIPRINT.moneypenny.local | AST-90 |
| mpazdocshare | mpazdocshare.moneypenny.local | AST-169 |

The other 28 agents report as their short name (e.g. MPATLHVHOST1 for MPATLHVHOST1.moneypenny.local) and match.

Knock-on effects:
- These 11 appear in Discovered as separate agent rows, and five became technology assets **named with the full name**: AST-168 mpwxautomate.moneypenny.local, AST-169 mpazdocshare…, AST-170 mpwxaadc…, AST-171 mpwxscript…, AST-177 mpwxexchange…. Every other server is named by its short name.
- "Servers the directory found without the agent" overstates the work left. Of its 24 lines, 13 are right, and they are 12 servers, because MPWXVEEAMBR is listed twice (in two cases). Three are appliances that can't take the agent (MPATLISE01, MPWXISE01, MPWXISE02). The nine Windows servers really without it are MPWXBACKUPGW, MPWXCSYNC01, MPWXINJIXO, MPWXVEEAMBR, MPWXVEEAMENT, MPWXWEB03, MPAZSQLTEST4, MPAZSQLVM4 and MPAZUSMC.

## What people see
- A server's name is compared without its domain and without case, everywhere the agent is matched with the directory: **mptestdb.moneypenny.local is MPTESTDB**. The agent page's "without the agent" list then shows only servers really without it.
- A server reporting through the agent is shown and named by its **short name**, as the directory names it, with the full name kept as an alias (search still finds it by either).
- A new technology asset made from an agent server takes the short name.
- The five assets already named with the full name are **not renamed by themselves**. Each shows a waiting update, "Name: mpwxautomate.moneypenny.local → MPWXAUTOMATE", for Update or Discard, as other differing values do.
- The same directory server isn't listed twice because its name appears in two cases (MPWXVEEAMBR / mpwxveeambr).

## Done when
- [ ] On production, the "without the agent" list drops to the 12 servers above, each once (fewer if Steve adds more agents first).
- [ ] The 11 servers show as reporting against their directory entry, and their Discovered rows join the directory's as the other 28 do, with no asset changing which record it is.
- [ ] Each of AST-168, 169, 170, 171 and 177 offers the short name as a waiting update, and Update renames it.
- [ ] A new server joining with a full name gets a short-named asset.
- [ ] Two servers with the same short name in different domains are not merged. If both exist, the full name decides, and nothing is guessed.
- [ ] Tests: full name vs short; case; a different domain; the "without the agent" list; an existing full-named asset getting the waiting update.

## Notes
- Checked 15 Dec on production: all 39 agent servers are attached to exactly one technology asset each, and none of the 111 hand-entered systems is a second record of any of them. So nothing is unmerged; this is about matching and naming.
- Also seen: AST-170 (mpwxaadc) carries 10.0.0.66, which is MPWXLANSWEEPER's address (AST-248). The agent reports mpwxaadc's own address as 10.0.0.185, so 10.0.0.66 is probably an old entered value. It's a data fix for Steve, not code.
- May touch the API (an alias, the waiting name update). If so it joins the chain.
- Code: the server agent's "reports for" name and its directory match (`without_agent` on the agent servers list), and where an agent server becomes an asset or a Discovered row.
