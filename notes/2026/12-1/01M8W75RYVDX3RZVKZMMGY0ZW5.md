---
id: 01M8W75RYVDX3RZVKZMMGY0ZW5
created: 2026-12-02T20:29:43.259777Z
updated: 2026-12-02T20:29:45.195187Z
type: task
title: 'Read now on an agent-reported technology asset: a button at the top of its page asks just that server for a fresh read at its next check-in'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2372
sprint: s5b5ggc
assignee: steve
label:
- feature
priority: medium
task_status: backlog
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