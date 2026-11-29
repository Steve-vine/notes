---
id: 01M8KBJQ0D37Y1WPVVQNCDTF5C
created: 2026-11-29T09:53:31.661753Z
updated: 2026-11-29T14:41:48.66174Z
type: task
title: 'Server ▸ Linux server (SSH): an action integration Compass reaches by SSH with a key, its identity confirmed once'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2267
sprint: stm49ky
comments:
- id: 01M8KR7EY2SWX22Q1KG61X4SYK
  author: Steve Vine
  at: 2026-11-29T13:34:34.434628Z
  text: |-
    Built and merged: PR #2267 (main 3d60958ae).

    What people see:
    - Admin ▸ Integrations ▸ Action ▸ Add ▸ Server offers **Linux server (SSH)**: address (22 unless given), a user name and a private key (Ed25519, or RSA of at least 2048 bits, without a passphrase), pasted once, never shown again, kept in the Secrets register as "SSH private key". No password sign-in. A .pub key, a key with a passphrase or a short RSA key is refused saying why.
    - **The server's identity**: the first Test connection reads the key the server presents and stops there — nothing signs in or runs. The page's "Server identity" panel shows its fingerprint (SHA256:…) and someone who can manage integrations clicks "Yes, this is APP01" (in the Activity log; Polaris can't). From then on a server presenting a different key is refused before sign-in: "APP01's identity has changed since it was confirmed. If the server was rebuilt, confirm its new identity on the integration's page", with a Warning in the Event log, until someone confirms the new one. Changing the address means confirming again; other edits keep it.
    - **Test connection** then signs in with the key and runs one fixed, harmless command: "Connected as compass on APP01: Ubuntu 24.04.1 LTS". It changes nothing.
    - Reads "Can change things" (account wording); internal addresses, owner, Switch off, Delete and Polaris's list work as for the other kinds. The register also words the Windows kind's secret "Windows account password".

    Technical: core/scripting/ssh.py on paramiko — Compass opens the socket to the vetted address, checks the host key before auth_publickey, no terminal, input closed. The identity lives in the integration's settings (no migration); new POST /integrations/action/{id}/identity confirms the fingerprint the person saw (409 if none offered, or it differs). Tests against a real in-process SSH server (tests/ssh_support.py), plus the API identity flow end to end and the form.

    Staging: the Linux test server is up (COM-2264); checked in this sprint's pre-UAT after the deploy.
- id: 01M8KW2JKN9TY99KKKFYM5EE5C
  author: Steve Vine
  at: 2026-11-29T14:41:48.661533Z
  text: |-
    Pre-UAT (staging e7116a0b9), as E2E Admin B: **Passed.**
    - Added "E2E Linux test server (UAT 134)" (ssh-test.compass.svc.cluster.local:22, user compass, key pasted from file). The first Test showed "…presents this identity: SHA256:xb8ZQ… (ssh-ed25519). If that's the server you expect, confirm it…", health left blank, nothing run. Confirmed; Test: "Connected as compass on app01-test: Ubuntu 24.04.5 LTS". Key never read back (hint …BuLM only).
    - Rebuilt the server with a new host key: Test refused ("…identity has changed since it was confirmed…"), health Failed, Warning in the Event log, the new fingerprint offered on the page. A script run was refused too ("…Nothing was sent"). Confirming the new identity let both through again.
    - Screenshot: ~/compass-uat/134/COM-2267/. Found: "Signs in as" read "User name and private key compass" → fixed forward in COM-2274.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**On the chain** (a new kind of action integration; the confirmed identity is new data). ADR 0190 §1, §5. After the Windows tasks.

## What people see
- **Admin ▸ Integrations ▸ Action ▸ Add ▸ Server** offers **Linux server (SSH)**.
- **Fields:** address, with port 22 unless given; a user name; and a private key (Ed25519 or RSA), pasted once, never shown again, and kept in the Secrets register. There's no password sign-in.
- **The server's identity:** the first Test connection shows the server's key fingerprint, and the person adding it confirms it ("Yes, this is APP01"). From then on, if the server shows a different key, Compass refuses to connect: "APP01's identity has changed since it was confirmed. If the server was rebuilt, confirm its new identity on the integration's page." Confirming a new identity needs the right to manage integrations, is in the Activity log, and the refusal is a Warning in the Event log.
- **Test connection** runs a fixed, harmless command and shows "Connected as compass on APP01: Ubuntu 24.04". It changes nothing.
- It reads **Can change things**, and works as the other kinds do in every other way: internal addresses, owner, Switch off, Delete, Polaris's list.

**Done when:** on staging, an admin adds the Linux test server and confirms its identity. Test connection reports the user, host and system. A changed identity is refused until confirmed again, and the key can't be read back.