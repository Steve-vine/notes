---
id: 01M8KBJQ0D37Y1WPVVQNCDTF5C
created: 2026-11-29T09:53:31.661753Z
updated: 2026-11-29T12:32:15.107747Z
type: task
title: 'Server ▸ Linux server (SSH): an action integration Compass reaches by SSH with a key, its identity confirmed once'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2267
sprint: stm49ky
assignee: steve
label:
- feature
priority: medium
task_status: active
---
**On the chain** (a new kind of action integration; the confirmed identity is new data). ADR 0190 §1, §5. After the Windows tasks.

## What people see
- **Admin ▸ Integrations ▸ Action ▸ Add ▸ Server** offers **Linux server (SSH)**.
- **Fields:** address, with port 22 unless given; a user name; and a private key (Ed25519 or RSA), pasted once, never shown again, and kept in the Secrets register. There's no password sign-in.
- **The server's identity:** the first Test connection shows the server's key fingerprint, and the person adding it confirms it ("Yes, this is APP01"). From then on, if the server shows a different key, Compass refuses to connect: "APP01's identity has changed since it was confirmed. If the server was rebuilt, confirm its new identity on the integration's page." Confirming a new identity needs the right to manage integrations, is in the Activity log, and the refusal is a Warning in the Event log.
- **Test connection** runs a fixed, harmless command and shows "Connected as compass on APP01: Ubuntu 24.04". It changes nothing.
- It reads **Can change things**, and works as the other kinds do in every other way: internal addresses, owner, Switch off, Delete, Polaris's list.

**Done when:** on staging, an admin adds the Linux test server and confirms its identity. Test connection reports the user, host and system. A changed identity is refused until confirmed again, and the key can't be read back.