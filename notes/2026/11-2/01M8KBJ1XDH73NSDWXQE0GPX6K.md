---
id: 01M8KBJ1XDH73NSDWXQE0GPX6K
created: 2026-11-29T09:53:10.061633Z
updated: 2026-11-30T12:29:20.44787Z
type: task
title: Staging has a Windows test server Compass can reach by PowerShell remoting, and a Linux test server it can reach by SSH
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2264
sprint: stm49ky
comments:
- id: 01M8KBS091M5TVMX8AZ011A2D1
  author: Steve Vine
  at: 2026-11-29T09:56:57.761509Z
  text: 'Decided (Steve, 29 Nov 2026): the Windows server being added for the Server Agent in sprint 133 is also the Windows test server for scripts, so no separate one. This task only adds what scripts need on it: PowerShell remoting over HTTPS (5986) with a certificate Compass can check, a test account for remoting, a test IIS application pool and a test service. Whatever the Server Agent''s checks rely on is left alone. A script restarting the test pool or service shouldn''t affect what the agent reads, but if it ever does, that will be noted here.'
- id: 01M8KR7PWP9NNEZWD9ZB646R1A
  author: Steve Vine
  at: 2026-11-29T13:34:42.582281Z
  text: |-
    Built and merged: PR #2272 (main 5d7f63826). Linux part applied on staging; the Windows part needs Steve (the sprint 133 server).

    **Linux — done.** scripts/infra/ssh-test.yaml runs an Ubuntu 24.04 twin of the server agent's rig (kept apart so scripts never touch what the agent reads) at ssh-test.compass.svc.cluster.local:22:
    - user compass, by key only (no passwords, no root); its private key is kept at ~/.config/compass-e2e/ssh-test-key, never in the repo;
    - a stable identity (host key in the ssh-test Secret): SHA256:xb8ZQVab1U2kU4EC01Zl2PkWEjU9xtZvJAsw6NsD9Qs;
    - compass may run exactly `sudo systemctl restart compass-test` without a password (a stand-in unit; any other unit is "not found", exit 5);
    - /srv/compass-test/notes.txt is writable.
    scripts/e2e/ssh-test-setup.sh makes the keys and Secret; `--new-host-key` "rebuilds" the server to test a refused identity.
    Checked on staging: signs in as compass on app01-test (Ubuntu 24.04.5 LTS); the sudo restart works; the file is writable; any other sudo fails with "a password is required" (no prompt); root is refused; the fingerprint matches. The check from staging's worker (Compass's own Test connection) follows the deploy, in pre-UAT.

    **Windows — for Steve.** On the Windows test server added for the server agent, run scripts/e2e/windows-remoting-test.ps1 once as an administrator. It opens PowerShell remoting over HTTPS (5986) with a self-signed certificate (written to C:\CompassTest\remoting-cert.pem, for the integration's "Trust this certificate"), makes a compass-scripts account (password shown once — add it to ~/.config/compass-e2e/browser-secrets.env as E2E_WINRM_PASSWORD) and an IIS application pool, CompassTest. Nothing the agent reads changes. Then approve its address and port 5986 under Internal addresses. (No separate test service: the app pool covers COM-2266's Done-when.)

    scripts/e2e/README.md lists every test server.
- id: 01M8KW280CMX2EWVK3R36FVD8N
  author: Steve Vine
  at: 2026-11-29T14:41:37.803864Z
  text: |-
    Pre-UAT (staging e7116a0b9): **Linux Passed; Windows Couldn't check.**
    - Linux: from staging's worker (Compass's own Test connection on "E2E Linux test server (UAT 134)", address approved under Internal addresses), an SSH session signed in by key and ran the harmless command: "Connected as compass on app01-test: Ubuntu 24.04.5 LTS". The server was later "rebuilt" (--new-host-key) to test refusal; its identity is now SHA256:266QfiuhDxG1yj2czRqZDbOs/Vnx51GPREw17XEOfak.
    - Windows: waits for Steve to run scripts/e2e/windows-remoting-test.ps1 on the sprint 133 server (see the earlier comment).
- id: 01M8M3X2DNRRPX4P0XP7BER1QB
  author: Steve Vine
  at: 2026-11-29T16:58:36.853369Z
  text: |-
    Fix from Steve's run on mpwxautomate: PR #2283 (main 1a9750467).
    - New-LocalUser refused the account description (68 characters; Windows allows 48): now "Compass pre-UAT scripts (test server only)".
    - The script used to remove any HTTPS remoting listener the server already had and make its own. It now keeps an existing one and uses its certificate; only a server with none gets a self-signed one (made once, friendly name "Compass remoting test"). The last lines say which certificate to trust: the written C:\CompassTest\remoting-cert.pem if self-signed, otherwise the issuing CA's.
    - Safe to run again; parse-checked with PowerShell.

    **Check on mpwxautomate:** the first run got past the listener step before it stopped, so if mpwxautomate had an HTTPS remoting listener before (used by other automation), it was replaced by a self-signed one. If so, put the original back (Get-ChildItem WSMan:\localhost\Listener shows the current one) before re-running; the new script then keeps it.
- id: 01M8P6WQNZ56HTP212TMQNGFTX
  author: Steve Vine
  at: 2026-11-30T12:29:20.447114Z
  text: The Windows half is parked with Windows remote scripting in COM-2305 (Steve, 30 Nov 2026). The Linux SSH test server (this task's other half) is done and in use by COM-2267/2268, so this task stays in Review for that part.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Independent** (test infrastructure only). ADR 0190, Consequences. Needed before the Windows and Linux script tasks can be checked on staging.

## What's needed
- **Windows: the sprint 133 Server Agent test server, used for both** (Steve, 29 Nov 2026). It's reachable from Compass's worker on PowerShell remoting over HTTPS (5986), with a certificate Compass can check (or its CA pasted on the integration). It needs a test account for remoting, and something harmless for scripts to change: an IIS application pool and a test service. Nothing the Server Agent's checks rely on is changed.
- **Linux:** the Server Agent's Ubuntu test server (or a twin) gains an SSH service with a test user that signs in by key, allowed to restart one test service with sudo and no password. It also needs a file scripts can write to.
- Both are approved under Internal addresses on staging, hold nothing real, and are listed in `scripts/e2e/README.md`, with their credentials beside the other test passwords (never in the repo).

**Done when:** from staging's worker, a remoting session to the Windows server and an SSH session to the Linux server each sign in and run a harmless command.