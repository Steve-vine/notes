---
id: 01M8KBJWZEV267240EHJDZGBKJ
created: 2026-11-29T09:53:37.774492Z
updated: 2026-11-29T13:50:58.132971Z
type: task
title: Scripts send checked commands to a Linux server over SSH, and read what comes back
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2268
sprint: stm49ky
comments:
- id: 01M8KS5ETSAC1S881E3K4WY4WH
  author: Steve Vine
  at: 2026-11-29T13:50:57.3696Z
  text: |-
    Built and merged: PR #2268 (main e7116a0b9).

    What people see:
    - A PowerShell or Python script can send to a Linux server: {"command": "sudo systemctl restart $Unit", "arguments": {"Unit": unit}}.
    - The same check as for Windows and SQL runs first, in the shell's syntax; an argument inside double quotes is refused (outside them Compass quotes it as one word). A command that breaks the rule is refused with the reason; nothing is sent.
    - Values are values: each $Name becomes its value quoted as one shell word, so "web; rm -rf /tmp/x" reaches the server as one plain argument (tested through a real /bin/sh).
    - Sent once from the worker with the integration's key, only to a server whose confirmed identity matches; a changed identity gets nothing (its new key is kept for a person to confirm, and the Event log has a Warning).
    - No prompts: no terminal and input closed, so a command that wants a password or an answer fails rather than waiting; sudo works only where the account may run that command without a password.
    - What comes back: JSON output read by path into the outputs, otherwise the whole text is the first output; a non-zero exit fails the run, showing what the command wrote to its error output.
    - The run shows the command, each argument, the exact line the server's shell received (hidden values as "(hidden)") and the exit status. Try it shows that line and sends nothing. Run now, Retry, workflows, the Event log, the outbound hold and Polaris's draft tool work as for Windows.

    Technical: ssh.with_arguments (quote-aware substitution of $Name/${Name} outside quotes and comments, shlex.quote), ssh.run_command, ssh.note_offered (shared with Test connection); the runner dispatches by kind and records "as_sent" for the shell. No migration, no API change. Tests: test_linux_commands.py (13, a real in-process SSH server and real /bin/sh).

    Staging check (restart the Linux test server's compass-test unit by name; a value with "; rm -rf /tmp/x"; a failing command) is part of this sprint's pre-UAT.
assignee: steve
label:
- feature
priority: medium
task_status: review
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