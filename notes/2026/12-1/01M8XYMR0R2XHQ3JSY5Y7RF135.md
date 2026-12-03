---
id: 01M8XYMR0R2XHQ3JSY5Y7RF135
created: 2026-12-03T12:39:05.49627Z
updated: 2026-12-03T12:39:20.382334Z
type: task
title: 'CHB-14 (host firewall) and CHB-18 (minimum password length) judge Linux servers rather than "Couldn''t tell": ufw''s own enabled setting is read, and the password rules'' minimum length'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2404
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (agent questions and judging only). Found 3 Dec on production with datadogmonitor (AST-176, Ubuntu 24.04.5).

## What happens now
- **CHB-14 · Host firewall is on** → Couldn't tell: "ufw's service is up, but whether it is enabled can't be read".
  - The ufw service always runs, even when ufw is disabled.
  - The agent's fallback counts firewall rules, but it only sees the older kind. Ubuntu 24.04 keeps them in nftables, so the count is 0 whether ufw is on or off.
  - On the server, `ufw status` says **inactive**, so it should fail.
- **CHB-18 · Minimum password length** → Couldn't tell: "Linux password rules (pwquality) can't be read by the agent". Linux was left unjudged when the check was built.
- Steve ran on datadogmonitor:
  - `ufw status`: **Status: inactive**.
  - `augeas` on `/etc/ufw/ufw.conf`: **nothing**. No reader is shipped for that file.
  - `augeas` on `/etc/security/pwquality.conf`: **nothing**, likewise.
  - `augeas` on `/etc/pam.d/common-password`: **reads fine**. The password rules are `pam_pwquality.so retry=3` (requisite), then `pam_unix.so obscure use_authtok try_first_pass yescrypt`, then `pam_sss.so use_authtok` (sufficient), then deny and permit.
  - `SELECT count(*) FROM iptables`: **0**.

## What Steve wants
- **CHB-14 on Linux:**
  - **Pass** when ufw's own setting says enabled (`ENABLED=yes` in `/etc/ufw/ufw.conf`, ignoring commented lines), or when firewalld or nftables is running, as today.
  - **Fail** when ufw is installed but disabled: "ufw is installed but disabled". datadogmonitor fails.
  - Rules held in nftables count as rules loaded, where the agent can see them.
  - Couldn't tell only when nothing can be read.
- **CHB-18 on Linux:** the minimum length is read from the password rules, in this order:
  1. `pam_pwquality`'s `minlen=` argument on its line;
  2. otherwise `minlen` in `/etc/security/pwquality.conf` (ignoring commented lines);
  3. otherwise pwquality's default of **8**.
  - Without pam_pwquality, `pam_unix`'s `minlen=`, otherwise its default of **6**.
  - It's judged against the company's minimum. The result says what it read and from where: "Minimum 8 (pwquality's default; no minlen set)".
  - Where `pam_sss` (directory sign-in) is in the rules, the result adds "directory accounts follow the directory's password policy". The verdict is about local accounts.
- **Reading files the agent has no reader for:** the agent may look for a line in a named file without parsing it (for example osquery's `yara` table with an inline rule, or shipping a reader with the agent). The builder chooses, keeping to the same rule as today: only named files, never file contents sent back beyond the setting's value.
- The same for Debian, and the Red Hat family where it applies (firewalld already judged; `pwquality.conf` and `/etc/pam.d/system-auth` or `password-auth`).

## Done when
- After datadogmonitor's next read: CHB-14 **fails** ("ufw is installed but disabled"), and CHB-18 is judged with its actual minimum (8 from pwquality's default, unless a minlen is found) against the company's minimum, noting directory accounts.
- A test covers: ufw enabled, ufw disabled, ufw not installed with nftables running; minlen on the pam line, in pwquality.conf, the default; pam_unix only; pam_sss present.