---
id: 01M8KBJWZEV267240EHJDZGBKJ
created: 2026-11-29T09:53:37.774492Z
updated: 2026-11-29T12:51:33.214377Z
type: task
title: Scripts send checked commands to a Linux server over SSH, and read what comes back
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2268
sprint: stm49ky
assignee: steve
label:
- feature
priority: medium
task_status: active
---
**On the chain.** ADR 0190 §2, §3, §5, §6. After Server ▸ Linux server (SSH).

## What people see
- A PowerShell or Python script can **send to** a Linux server. It hands back a command and its values: `{"command": "sudo systemctl restart $Unit", "arguments": {"Unit": unit}}`.
- **The same check as for Windows and SQL** runs before anything is sent; a command that breaks the rule is refused with the reason.
- **Values are always values.** Each `$Name` is replaced by the value quoted as a single argument, so the server's shell sees one word, whatever the value holds.
- **Compass sends it** from the worker with the integration's key, and only to a server whose confirmed identity matches. It's sent once and never retried by Compass.
- **There are no prompts.** A command that needs elevated rights uses sudo with the account allowed to run it without a password; a command that asks for input fails rather than waiting.
- **What comes back:** output that is JSON is read by path; otherwise the whole text is the first output. A **non-zero exit status** fails the run, showing what the command wrote to its error output. The time limit, the run record ("Sent to APP01: this command, exactly"), Try it, Retry, workflows, the Event log, the outbound hold and Polaris work as for Windows.

**Done when:** on staging, a Python script restarts the Linux test server's test service named by its input. Try it shows the command and sends nothing. Run now restarts it, and the run shows the command exactly as sent. A value containing `; rm -rf /tmp/x` reaches the server as one plain argument. A command that exits non-zero fails the run with its error output.