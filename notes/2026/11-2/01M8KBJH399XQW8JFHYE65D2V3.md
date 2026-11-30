---
id: 01M8KBJH399XQW8JFHYE65D2V3
created: 2026-11-29T09:53:25.609459Z
updated: 2026-11-30T12:29:18.630617Z
type: task
title: Scripts send checked commands to a Windows server, and read what comes back
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2266
sprint: stm49ky
comments:
- id: 01M8KPXSKC3YS1J7V3YA1D074P
  author: Steve Vine
  at: 2026-11-29T13:11:49.100266Z
  text: |-
    Built and merged: PR #2265 (main 0f9487a6e).

    What people see:
    - A PowerShell or Python script can send to a Windows server. It hands back a command and its values: {"command": "Restart-WebAppPool -Name $Pool", "arguments": {"Pool": pool}}.
    - Before anything is sent, Compass checks it under ADR 0189's rule: every word in the published script (quoted text word for word), numbers anywhere, a declared list's values count as script text; every $Name is a given argument (PowerShell's own $_, $true… and variables the command sets itself are fine); every argument is used. A command that breaks it is refused with the reason, and nothing is sent.
    - Values are values: each argument is a parameter of one script block (param($Pool) …), so "Intranet; Stop-Computer" arrives as plain text.
    - Sent once from the worker with the integration's account, within the script's time limit; past it, Compass stops it and the run says it may have done part of its work.
    - What comes back: JSON output read by path into the outputs, otherwise the whole text is the first output; anything written to the error stream fails the run (first part shown, rest kept); Compass's own password is hidden wherever it appears.
    - The run shows "Sent to WEB01: this command, exactly", each argument ("(hidden)" for hidden ones) and what it wrote. Try it shows the command and sends nothing. The outbound hold stops it. Polaris's draft tool knows the shape.
    - The script form offers Windows servers under "Sends to", with an outputs hint (end with | ConvertTo-Json for several outputs).

    Technical: core/scripting/command_text.py (tokenizer for PowerShell and POSIX shell), generated.command_request/check_command, the runner's "command" kind, windows.run_command (begin/poll with a deadline, stop on overrun). No migration, no API change. Tests: test_windows_commands.py (rule, script block, runner through the local sealed runner with the remoting send faked).

    Not yet checkable on staging: needs the Windows test server (COM-2264, Steve adding the sprint 133 server).
- id: 01M8KW2EBHCN1BBNZ447EAP89V
  author: Steve Vine
  at: 2026-11-29T14:41:44.305431Z
  text: 'Pre-UAT (staging e7116a0b9): **Couldn''t check** (no Windows test server yet — COM-2264). The shared parts are proven on Linux: the same command rule (a word not in the script refused before sending), the run record, Try it sending nothing, Event log entries. Steve, once the server is ready: a PowerShell script returning {''command'': ''Import-Module WebAdministration; Restart-WebAppPool -Name $Pool'', ''arguments'': {''Pool'': ...}} on the CompassTest pool; Try it, Run now, and a value containing "; Stop-Computer".'
- id: 01M8P6WMTX98MQA832VC64SV83
  author: Steve Vine
  at: 2026-11-30T12:29:17.53289Z
  text: 'Cancelled (Steve, 30 Nov 2026): Windows remote scripting is parked, moved to COM-2305 (with the options: an existing Ansible controller, or Azure Arc Run Command). The checked-command rule and run record built here are shared with Linux and stay in use (COM-2268). Also found and recorded on COM-2305: a restricted remoting endpoint would refuse a command sent the way Compass sends it today.'
assignee: steve
label:
- feature
priority: medium
task_status: cancelled
---
**On the chain.** ADR 0190 §2, §3, §6. After Server ▸ Windows server.

## What people see
- A PowerShell or Python script can **send to** a Windows server. It hands back a command and its values: `{"command": "Restart-WebAppPool -Name $Pool", "arguments": {"Pool": pool}}`.
- **Before anything is sent,** Compass checks the command under ADR 0189's rule:
  - every word is in the published script, quoted text word for word;
  - numbers may appear anywhere, and a declared list's values count as script text;
  - each `$Name` must be given under `arguments`.

  A command that breaks the rule is refused with the reason, and nothing is sent.
- **Values are always values.** Each argument reaches the server as a parameter of the command, never as text inside it.
- **Compass sends it** from the worker, with the integration's account; the script never sees the password. It's sent once and never retried by Compass.
- **What comes back:** output that is JSON is read by path into the declared outputs (`Id`, `result.name`); otherwise the whole text is the first output. Compass's own password is hidden wherever it appears.
- **A run fails** when the command writes an error (the first part shown, the rest kept), runs past its time limit (saying it may have done part of its work), or can't connect.
- The run shows **"Sent to WEB01: this command, exactly"** with each argument (hidden values as "(hidden)"), then what came back and the outputs.
- Try it shows the command without sending it. Preview, Run now, Retry, workflows, Actions, the Event log and the outbound hold work as for SQL scripts.
- Polaris drafts, previews and tries such scripts, and knows the shape; it never runs or publishes them.

**Done when:** on staging, a PowerShell script recycles the test IIS application pool named by its input. Try it shows the command and sends nothing. Run now recycles it, and the run shows the command exactly as sent and what came back. A command with a word not in the script is refused before sending. A value containing `; Stop-Computer` reaches the server as plain text.