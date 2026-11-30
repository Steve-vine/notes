---
id: 01M8P6WBKEZ1P4JGYQZCMT1PD1
created: 2026-11-30T12:29:08.078275Z
updated: 2026-11-30T12:29:28.340631Z
type: task
title: Scripts make changes on Windows servers without any security change on the servers themselves (parked)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2305
assignee: steve
label:
- feature
priority: low
task_status: backlog
---
**Parked** (Steve, 30 Nov 2026). Replaces COM-2265 and COM-2266 (cancelled), and the Windows half of COM-2264 (its Linux half is done). ADR 0190's Windows part needs amending before this is picked up.

## Why it's parked
Sprint 134 built Server ▸ Windows server: Compass reaching into a Windows server by PowerShell remoting over HTTPS, with checked commands (COM-2265, COM-2266, merged, on staging, not released). Testing it against mpwxautomate showed that reaching *into* a Windows server needs setup on **every** server:
- remoting switched on over HTTPS, with a certificate, and the firewall opened (5986);
- an account allowed to sign in remotely **as an administrator**. mpwxautomate is Entra-joined, not AD-joined, so there's no central account that works: Entra ID accounts can't be used for remoting from Linux, and a local account is stripped of its admin rights over the network unless a security setting (`LocalAccountTokenFilterPolicy`) is loosened on each server.

Steve's requirement: **no security-policy or direct changes on the target servers.** Direct remoting can't meet it.

What did work: the Twingate route to the server, the approved internal address, the self-signed certificate pasted into "Trust this certificate", and the sign-in refused with a clear reason. Linux servers over SSH work end to end (COM-2267, COM-2268).

Also found: a **restricted remoting endpoint** (the "session configuration" field) would refuse a script's command as Compass sends it today (a small script with its values bound as parameters); it accepts only plain commands with their parameters. Relevant if direct remoting is ever revived.

## Options when it's picked up
1. **An Ansible controller Moneypenny already runs** (AWX, Ansible Automation Platform or Semaphore) that already manages the servers: Compass asks it to run a named job template with values. Nothing changes on the servers; Compass holds no server credentials; what can run is fixed in reviewed playbooks. Close to the existing Web/API action integration. Adopting Ansible from scratch brings back the per-server setup (WinRM or OpenSSH plus an account).
2. **Azure Arc Run Command** (or AWS Systems Manager for EC2), if the servers are already connected: Compass asks the service to run the command; its own agent runs it. Access is one Entra app with permission to run commands on those machines.
3. Not recommended: let the server agent act (reverses ADR 0187's "never acts on a server"; a remote-execution agent on every server is a high-value target).

## Before choosing
- Does Moneypenny run an Ansible controller that manages the Windows servers?
- Are the Windows servers Azure Arc-connected?

## Left in place
- The Windows server kind is merged on main and on staging, unreleased (decide before the next release whether to hide it from Add).
- On mpwxautomate (test setup, to undo when convenient): the `compass-scripts` local account, the HTTPS remoting listener with its self-signed certificate ("Compass remoting test"), the firewall rule CompassRemotingHttps, the IIS app pool CompassTest. The Twingate resource for mpwxautomate:5986.
- On staging, the test integration "E2E Windows test server (UAT 134)" and the approved address mpwxautomate.moneypenny.local:5986 were removed.