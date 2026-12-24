---
id: 01MAMEFRRNWTNH6PSTEWJRDFS8
created: 2026-12-24T16:34:58.965147Z
updated: 2026-12-24T16:35:08.017657Z
type: task
title: 'Polaris can add and remove value rules and save transient rules: Inventory splits into two Copilot areas to make room'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2715
sprint: shmmcvn
assignee: steve
priority: high
task_status: active
---
Found 24 Dec while setting up production (steps 3 and 6). ADR 0202 §7 promised Polaris "ownership rules, with a preview". COM-2665 left them out because the Inventory area was at Copilot Studio's 128-tool limit (ADR 0144), and nothing followed. Transient rules (COM-2683) were cut down to a single propose/preview tool for the same reason, so saving them is screen-only.

**Done when:**
- Inventory is split into two areas, each with its own assistant address and Copilot agent, both under 128 tools. Inventory keeps assets, software, data, services and devices. A new **Discovery** area takes Discovered, discovery rules, transient rules, value rules and connections. The all-areas address is unchanged. Copilot users are told which agent to add, and the area list and instructions name the new area.
- Polaris can list value rules (with values set and held), preview one (what it would set, from what to what, and what a person's edit holds), add one and remove one, with the same rights as the screen. Adding always previews first, and the person agrees before it saves.
- Polaris can save and remove a transient rule it has proposed or previewed, after the person agrees.
- The area-limit test passes; the tools are tested against real Postgres.