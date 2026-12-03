---
id: 01M8W75RYVDX3RZVKZMMGY0ZW5
created: 2026-12-02T20:29:43.259777Z
updated: 2026-12-03T03:11:09.340206Z
type: task
title: 'Read now on an agent-reported technology asset: a button at the top of its page asks just that server for a fresh read at its next check-in'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2372
sprint: s5b5ggc
comments:
- id: 01M8WF9QTHG87QW80KVNWNVZKQ
  author: Steve Vine
  at: 2026-12-02T22:51:41.7769Z
  text: |-
    Merged: PR #2376 (22cfd18c3), 2 Dec 22:51. Migration 0991_agent_server_read_now (a per-server request on the agent's server record). ADR 0187 §5 amended.

    What people now see
    - A Read now button in a technology asset's page header, beside Start a risk assessment, only when a server under the asset reports through the server agent, only for Inventory admins (the same right as the company-wide Read now), and not on a decommissioned asset.
    - Pressing it asks that server only for its full read (software, updates, configuration and its switched-on server checks) at its next check-in, within five minutes. Other servers aren't asked.
    - While waiting it reads "Asked - at next check-in" and can't be pressed again; when the read arrives, the page refreshes its software, patch level, configuration checks and vulnerabilities without a reload.
    - A server that hasn't checked in for over a day says so beside the button ("Last checked in 3 days ago. It will be read when it next checks in.").
    - The asset's History records who asked ("asked SRV01 to read now, at its next check-in"); the request clears when the read arrives.
    - Polaris can ask one server to read now, by its name as the agent shows it or by its asset reference (AST-170).
    - The company-wide Read now on the server agent's settings is unchanged.

    Tested: integration tests on real Postgres (only that server asked, request cleared on read, History line, hand-entered asset refused, viewer can't press, silent server flagged, Polaris by reference and name), plus unit and screen tests.
- id: 01M8WY4TGW7G65S0VX0TWKZQ9C
  author: Steve Vine
  at: 2026-12-03T03:11:09.340057Z
  text: |-
    Pre-UAT: **Passed**, except two steps I **Couldn't check**: Polaris, and someone without the right (staging 89428eb1b, E2E Test Company, as E2E Admin A)

    - **Button:** srv-rig-ubuntu (AST-69) has Read now in its page header, beside Confirm accurate and Edit.
    - **Waiting state:** I pressed it at 03:05:39. It turned into a greyed "Asked - at next check-in" that can't be pressed.
    - **The read arrives:** with the page left open and no reload, the button went back to "Read now" at 03:10:23, about 4 min 45 s later. The server agent list shows srv-rig-ubuntu last read at 03:10:10. Seen by now says "last read 3 Dec 2026".
    - **Only that server:** srv-rig-rocky checked in at 03:10:01 but wasn't read; its last read stayed at 02:50, from an earlier Read now on it at 02:45 by someone else. mpwxautomate isn't reporting.
    - **History:** "asked srv-rig-ubuntu to read now, at its next check-in", 3 Dec 03:05, by e2e-admin-a.
    - **Silent server:** mpwxautomate.moneypenny.local (AST-71, last check-in 30 Nov) shows "Last checked in 2 days ago. It will be read when it next checks in." beside the button. I didn't press it.
    - **Hand-entered asset:** AST-76 (hand-entered) has no Read now button.
    - **Someone without the right: Couldn't check.** On staging only admin accounts can open Inventory, so there was no non-admin page to look at. The build's tests cover a viewer.
    - **Polaris: Couldn't check.** My staging connector doesn't list a tool to ask one server to read now; its tool list is probably cached from before this deploy. Steve: in a fresh Polaris session on staging, ask it to have AST-70 read now.

    Screenshots: ~/compass-uat/sprint-136/COM-2372/ (01-read-now-in-header, 02-asked-at-next-check-in, 03-silent-server-note, 04-read-arrived-history).
    Left in E2E Test Company: one Read now request on srv-rig-ubuntu, already met.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Likely on the chain**: today's Read now is one request for the whole company (it stamps the company's server agent connection), so asking one server needs a per-server request (probably a migration) and a new API route. Asked for by Steve while testing production, 2 Dec.

## What happens now
Read now exists only on the company's Server agent settings (Admin ▸ Integrations ▸ Server agent). It asks **every** reporting server to send everything at its next check-in. On a technology asset that reports through the agent (e.g. AST-170 mpwxaadc), there's no way to refresh that one server. You either wait up to six hours for its own read or re-read the whole estate.

## What Steve wants
- A **Read now** button at the **top of the technology asset's page** (in the page header's actions), shown only when the asset reports through the server agent.
- Pressing it asks **that server only** to send its full read (software, updates, configuration, and the switched-on server checks) at its next check-in, within five minutes, instead of waiting for its six-hourly read.
- While it's waiting, the button reads **"Asked — at next check-in"** (or similar) and can't be pressed again. When the read arrives, the page refreshes its software, updates and checks without a reload, using the same "being read / last read" pattern as the other Read now buttons (ReadState).
- If the server hasn't checked in for over a day, say so beside the button ("Last checked in 3 days ago — it will be read when it next checks in"), not a silent wait.
- Same permission as the existing Read now (inventory admin). Anyone who can't use it doesn't see the button.
- The company-wide Read now on the Server agent settings stays as it is.
- **Polaris:** a tool to ask one agent server for a read now, by server name or asset reference.
- It's recorded in the asset's activity log (who asked, when).

## Done when
- In E2E Test Company, on an agent-reported asset, Read now shows the waiting state, and within five minutes the server's read arrives and the page updates without a reload. Other servers aren't asked.
- The button doesn't appear on a hand-entered asset, or for someone without the right.
- A server that hasn't checked in recently shows the note.
- Polaris can ask one server to read now.