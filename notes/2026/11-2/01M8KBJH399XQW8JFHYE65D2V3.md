---
id: 01M8KBJH399XQW8JFHYE65D2V3
created: 2026-11-29T09:53:25.609459Z
updated: 2026-11-29T12:19:04.296567Z
type: task
title: Scripts send checked commands to a Windows server, and read what comes back
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2266
sprint: stm49ky
assignee: steve
label:
- feature
priority: medium
task_status: active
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