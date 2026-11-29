---
id: 01M8K997T8GRR4WMCRKECECNS0
created: 2026-11-29T09:13:24.040135Z
updated: 2026-11-29T09:53:46.127488Z
type: task
title: Scripts reach Windows servers (PowerShell remoting) and Linux servers (SSH) through checked commands; evidence stays with the Server Agent
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2262
sprint: stm49ky
comments:
- id: 01M8K9YT50SMYH741S3TV8EBS5
  author: Steve Vine
  at: 2026-11-29T09:25:10.943877Z
  text: |-
    ADR 0190 written, status Proposed, in PR #2259 (auto-merge): decisions/0190-scripts-reach-windows-and-linux-servers.md. It holds your decisions (action only; checked commands) and spells out:
    - Arguments always reach the server as values, never code: on Windows as the command's own parameters, on Linux as one quoted word each.
    - What comes back is read as JSON when it is JSON, otherwise as text.
    - A run fails on an error, a non-zero exit, or its time limit, and is never resent by Compass.
    - Windows is HTTPS only, with the certificate checked. An optional restricted remoting endpoint lets a server limit the account itself.
    - Linux is key-only, with the server's identity confirmed once. A changed identity is refused until someone confirms it again.
    - There are no password prompts: sudo has to be allowed without a password.
    My calls for you to overturn are in its "Calls" section. Next step: you accept it, then I break the build into tasks (Windows first, then Linux).
- id: 01M8KBK47VPSBCFYT9MAVXJKG6
  author: Steve Vine
  at: 2026-11-29T09:53:45.211485Z
  text: |-
    ADR 0190 written (#2259) and accepted by Steve on 29 Nov 2026 (#2260, marked Accepted (2026-11-29)), which is this task's Done when. The build is broken into five tasks in this sprint:
    - COM-2264: staging test servers (Windows remoting, Linux SSH).
    - COM-2265: Server ▸ Windows server integration.
    - COM-2266: scripts send checked commands to Windows.
    - COM-2267: Server ▸ Linux server (SSH) integration, with its identity confirmed once.
    - COM-2268: scripts send checked commands to Linux.
assignee: steve
label:
- feature
priority: low
task_status: review
---
**On the chain** (new kinds of action integration; a migration and API changes are likely). An ADR is written first, from the decisions below.

## Decided (Steve, 29 Nov 2026)
1. **Scripts only.** Windows and Linux servers become kinds of **action** integration, for scripts that change things. They are **not** Collection (evidence) sources: evidence from servers stays with the Server Agent (ADR 0187), which reads them from the inside. That avoids two ways of reading the same server, and avoids proving a Windows or Linux login read-only, which isn't reliable.
2. **Checked commands.** A PowerShell or Python script builds a command for the server, and Compass checks it before sending, as it does SQL today (ADR 0189 §3):
   - every word of the command must be in the published script;
   - quoted text must appear in the script word for word;
   - numbers may appear anywhere;
   - values worked out at run time go as **arguments**, never pasted into the command;
   - a value from a document's list counts as script text, as it does for SQL.

   A script can't send anything it doesn't already contain. Compass runs the command with the integration's own account. The script never sees the credential, and the run shows exactly what was sent and what came back.

## Settled with it (engineering)
- **Server ▸ Windows server:** reached by PowerShell remoting over HTTPS (WinRM, port 5986) with a domain or local account. Values go as real parameters to the command, never as text.
- **Server ▸ Linux server (SSH):** reached by SSH with a key. Compass quotes each value as a single argument. Test connection shows the server's host key fingerprint, which the person adding it confirms once; after that, Compass refuses to connect if it changes.
- **Test connection:** says which account, which server and what operating system it reached, and changes nothing.
- **Unchanged rules:** an internal address needs approving under Internal addresses; the outbound hold applies; the run, the Event log and Polaris treat these runs as they treat SQL and web-service runs. Polaris drafts and previews but never runs or publishes.
- The account can do whatever it's allowed to on the server, so the page warns, as for SQL: "Grant it only what your scripts need."

**Done when:** the ADR is accepted. The build is then broken into tasks (Windows first, then SSH), each ending on staging with a script that changes something on a test server, its command shown exactly as sent.