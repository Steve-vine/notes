---
id: 01M8P967XGWD23JR7J3M6ZH9NG
created: 2026-11-30T13:09:29.136715Z
updated: 2026-11-30T14:03:28.019872Z
type: task
title: A Misconfiguration vulnerability's title names the problem, not the server ("Administrators include accounts not on the allowed list (CHB-17)"), and what was seen names the accounts
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2312
sprint: srsrrbg
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (wording of raised vulnerabilities and check results; no migration or API change expected). Fix forward for COM-2280 and COM-2296. Steve found it on 30 Nov.

## What's wrong
Vulnerabilities grouped by issue show **"mpwxautomate.moneypenny.local: 1 local account(s) in Administrators aren't on the allowed list"**. Expanded, it covers mpwxautomate **and srv-rig-ubuntu**. Each failing server's vulnerability is titled "<server>: <what was seen on that server>", and the group takes the first one's title. So a group about two servers is named after one of them, with that server's wording. The server is already shown as the vulnerability's system, so it doesn't belong in the title.

srv-rig-ubuntu does fail CHB-17: "1 account(s) can administer it but aren't on the allowed list", probably the container image's own "ubuntu" account in the sudo group. But neither result says **which** account, so nobody can act on it without logging on to the server.

## What people see after the fix
- **The title names the problem**, the same for every server, e.g.:
  - "Administrators include accounts not on the allowed list (CHB-17)";
  - "TLS 1.0 and TLS 1.1 are on (CHB-22)";
  - "System drive isn't encrypted (CHB-13)";
  - for custom checks: "The cron service isn't running (CHC-28)".

  Grouping by issue then reads correctly, and the system column says which servers.
- **The server and what was seen** go in each vulnerability's description and its sighting: "mpwxautomate.moneypenny.local: Administrators also holds SVC-BACKUP (local)", "srv-rig-ubuntu: ubuntu can use sudo (member of sudo)".
- **The administrators check names the accounts**, in the check's results and on the Configuration card too: "Not on the allowed list: SVC-BACKUP", rather than "1 local account(s)…".
- **No more "(s)":** counts read naturally ("1 account", "2 accounts").
- **Existing vulnerabilities** take the new title at the server's next read, unless a person has changed the title, as COM-2296 does.

## Notes (technical)
- `core/server_agent/misconfiguration.py` builds titles as "<server>: <seen>"; COM-2296 extended it for custom checks. Use a per-check problem title instead: the check's name turned into the problem, or a short "failing title" kept beside each built-in check's default severity, and for custom checks taken from the check's name. Put the server and what was seen into the description and the sighting's "seen".
- CHB-17 (Windows: the Administrators group answer; Linux: sudo, wheel and admin members plus sudoers rules) should list the unallowed account names in what was seen. Names are data from the server: show them, never act on them.

**Done when:**
- In CI, two servers failing CHB-17 raise vulnerabilities with the same title, and each description names its server and accounts. A custom check's title has no server in it.
- On staging, the grouped entry reads "Administrators include accounts not on the allowed list (CHB-17)", covering mpwxautomate and srv-rig-ubuntu, and each says which accounts.