---
id: 01M8P967XGWD23JR7J3M6ZH9NG
created: 2026-11-30T13:09:29.136715Z
updated: 2026-11-30T15:58:02.729545Z
type: task
title: A Misconfiguration vulnerability's title names the problem, not the server ("Administrators include accounts not on the allowed list (CHB-17)"), and what was seen names the accounts
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2312
sprint: srsrrbg
comments:
- id: 01M8PG9Q589W6V47MRYK94GPAP
  author: Steve Vine
  at: 2026-11-30T15:13:43.080551Z
  text: |-
    Built: PR #2321, merged to main (goes to staging with the sprint's deploy).

    What people see:
    - A Misconfiguration vulnerability's title names the problem, the same on every server. For example "Administrators include accounts not on the allowed list (CHB-17)", "System drive isn't encrypted (CHB-13)" and "SMBv1 is on (CHB-15)". So the grouped-by-issue entry for CHB-17 reads that way and covers mpwxautomate and srv-rig-ubuntu, and the system column says which servers.
    - A custom check's title is its name turned round, with no server in it: "The cron service isn't running (CHC-28)". A name that can't be turned round reads "Fails: <name>", for example "Fails: No world-writable files in /etc".
    - The server and what was seen are in each vulnerability's description and its sighting: "What was seen on mpwxautomate.moneypenny.local: Not on the allowed list: SVC-BACKUP".
    - The administrators check (CHB-17) names the accounts everywhere it's shown: in the check's results, on the Configuration card and on the vulnerability.
      - Windows: "Not on the allowed list: SVC-BACKUP".
      - Linux: "Not on the allowed list: ubuntu (member of sudo)", or "deploy (sudoers rule)" when the account is named in a sudoers rule.
      - Names are only shown, never acted on: at most ten, then "and N more".
    - No more "(s)". Counts read "1 account besides root has user ID 0: toor" and "2 accounts have an empty password: …", and these also name the accounts.
    - Existing vulnerabilities take the new title at the server's next read, unless a person has changed the title. If Compass wrote the description, it is updated too, so it names the server.

    What differed and why:
    - TLS's title reads "TLS 1.0 or TLS 1.1 is on (CHB-22)", not "TLS 1.0 and TLS 1.1 are on": a server with only one of them on fails the check too, so "and" would be wrong for it.

    What Steve should check on staging, after the next read:
    - Vulnerabilities grouped by issue show "Administrators include accounts not on the allowed list (CHB-17)" covering mpwxautomate and srv-rig-ubuntu.
    - Each server's vulnerability, and its Configuration card, say which accounts. srv-rig-ubuntu's is probably "ubuntu (member of sudo)".
- id: 01M8PJTWF95JK67JZXM1M0PZH9
  author: Steve Vine
  at: 2026-11-30T15:58:02.729329Z
  text: |-
    **Pre-UAT: Passed** (staging 10369550b, 30 Nov ~15:55)

    **Steps:** after the deploy and a fresh read, looked at the E2E Test Company's open Misconfiguration vulnerabilities, ungrouped and grouped by issue, and opened the two CHB-17 ones.

    **Seen:**
    - **Titles name the problem only:**
      - "System drive isn't encrypted (CHB-13)"
      - "TLS 1.0 or TLS 1.1 is on (CHB-22)"
      - "Neither SELinux nor AppArmor is enforcing (CHB-31)", twice
      - "IP forwarding is on (CHB-34)"
      - "Administrators include accounts not on the allowed list (CHB-17)", on both VUL-85 and VUL-88
    - **Grouped by issue:** the two CHB-17 vulnerabilities group together as one issue, "on 2 systems".
    - **VUL-85** (srv-rig-ubuntu): "What was seen on srv-rig-ubuntu: Not on the allowed list: ubuntu (member of sudo)".
    - **VUL-88** (mpwxautomate): "What was seen on mpwxautomate.moneypenny.local: Not on the allowed list: compass-scripts".
    - **Existing ones retitled:** they took the new titles at the read.

    **Worth knowing:**
    - mpwxautomate's unallowed administrator is **compass-scripts**, the account the Windows test-server script set up for Compass's scripting. Either add it to the allowed list or take it out of Administrators.
    - One older custom-check vulnerability, VUL-89, keeps its old title. It had already closed, wrongly, when CHC-28 was switched off; that's logged as COM-2321.
assignee: steve
label:
- bug
priority: medium
task_status: review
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