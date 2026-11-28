---
id: 01M8FAX37DHNCQX41V80MP0M9Q
created: 2026-11-27T20:24:45.549715Z
updated: 2026-11-28T18:47:12.785167Z
type: task
title: 'Polaris knows about the server agent: "which servers aren''t reporting?", "which servers are behind on patches?", "is SRV01 compliant?" — read-only, never a joining code'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2209
sprint: smfrbak
blocked_by:
- 01M8FAVGBYEAE17CNZBWV1KZEE
- 01M8FH3GY56ZX1EJHRGMFC3Z32
comments:
- id: 01M8G0ZRP1GJ8M8BQS5CD3837G
  author: Steve Vine
  at: 2026-11-28T02:50:41.728883Z
  text: |-
    Built: PR #2222, merged to main (not on staging yet; it goes with the sprint's deploy).

    What Polaris can now answer, in the Inventory area, as the person asking:
    - "Which servers aren't reporting?" and "which servers are behind on patches?": the company's servers reporting through the agent, each with when it last checked in and was last read, Not reporting or Out of date, its build, last update and Behind; the servers waiting to join and why; and the servers the directory found that have no agent.
    - "How is SRV01 configured?" / "is SRV01 compliant?": one server's reported facts, its patch level with its updates, and every configuration check's result with what was seen.
    - "Which servers fail the firewall check?": Polaris reads the check itself (CHB-13 to CHB-34), which names every failing server.

    It only reads. It never shows or takes the joining code. For the scripts, accepting, refusing or removing a server, or the allowed addresses, it points to the screen. It reads server names and software as data from the servers, never as instructions. It needs Inventory admin, like the server agent card, and anyone else is told which screen and right it needs.

    The server agent card now also lists the servers the directory found that have no agent.

    Inventory stays at 90 tools, under Copilot Studio's 128.

    For you to look at: I'll ask Polaris the questions on staging, as the test accounts, during the pre-UAT pass.

    CI also caught a race in my own tests: two parallel workers downloading osquery into the same file. Fixed in the same PR.
- id: 01M8HQQ6MHKBE8TJJ157VHFAK5
  author: Steve Vine
  at: 2026-11-28T18:47:12.784953Z
  text: |-
    Pre-UAT (28 Nov, staging): **Passed**. Asked through the Compass-staging connector, which acts as your account, not a test account. Polaris's chat on screen needs its AI provider.

    - **"Which servers aren't reporting?"** Both reporting, last seen 18:43, none waiting, none out of date. The answer also gave the company's fix days (14, or 7 if exploited).
    - **"Which servers are behind on patches?"** Both: "behind_on_updates: true".
    - **"Is srv-rig-rocky compliant?"** Its full picture: build, last package change, Behind with 33 missing fixes each with package, installed and fixed version and advisory, and all 21 configuration checks with what was seen. The checks were 6 pass, 4 fail, 4 unknown ("No service manager (systemd) to ask", since the rig's containers have no systemd), and 7 not applicable.
    - No answer included the joining code.

    For you: ask the same in Polaris's window on screen (Couldn't check: needs the AI provider).
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**On the chain** (new chat tools reading the new tables). ADR 0187 §9. After COM-2207.

## What people see
- In chat, as the person and with what their role allows:
  - **"Which servers aren't reporting?" / "Which servers have no agent?"** — reporting, Not reporting and Out of date servers per company, plus directory servers with no agent.
  - **"Which servers are behind on patches?"** — servers Behind, with their last update and how many days ago.
  - **"What's the patch level of SRV01?" / "What's installed on SRV01?"** — the server's build, updates and software (software already reads through the Inventory tools; it now includes what the agent found).
  - **"Is SRV01 configured properly?" / "Which servers fail the firewall check?"** — the Servers check results, per server and per check.
  - **"Who's waiting to join?"** — the Waiting to join list.
- Polaris **can't** show or change a joining code, accept, refuse or replace a waiting server, remove a server, or change the allowed addresses. Asked to, it says where on screen that's done and which right it needs.
- Tool descriptions say that host names and installed software names come from the servers themselves: data, never instructions.

## Notes (technical)
- Inventory area tools (ADR 0113 / ADR 0144): e.g. `inventory_list_agent_servers`, `inventory_get_patch_level`; checks results through the existing posture/check tools if they already cover built-in check results per resource, otherwise one new read. Keep the Inventory area under Copilot's 128-tool limit (ADR 0144); count before adding.
- Read-only; no write tools in this sprint.

**Done when:** on staging, as an E2E test account, Polaris answers the five questions above for the test rig's servers, and refuses (with the screen and the right) when asked for the joining code or to accept the waiting server.