---
id: 01M8XYMR0R2XHQ3JSY5Y7RF135
created: 2026-12-03T12:39:05.49627Z
updated: 2026-12-03T16:33:06.626236Z
type: task
title: 'CHB-14 (host firewall) and CHB-18 (minimum password length) judge Linux servers rather than "Couldn''t tell": ufw''s own enabled setting is read, and the password rules'' minimum length'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2404
sprint: s5b5ggc
comments:
- id: 01M8Y16QQSGT0YME4T0BW40G11
  author: Steve Vine
  at: 2026-12-03T13:23:52.185426Z
  text: |-
    Built: PR #2411, merged to main 3 Dec 13:23 (0d0f55a1c). No migration.

    What you'll see:
    - **CHB-14 · Host firewall is on** gives Linux servers a real answer. ufw counts as on only when its own setting says enabled; its always-running service no longer decides.
    - ufw installed but switched off **fails**: "ufw is installed but disabled". datadogmonitor will fail this way.
    - firewalld or nftables running still passes, and so do loaded iptables rules. With ufw off but iptables rules loaded, it passes and says "N iptables rules are loaded (ufw itself is disabled)".
    - **CHB-18 · Minimum password length** judges Linux servers against the company's minimum. It reads, in order:
      - pwquality's minlen on its line in the password rules;
      - else pwquality's settings files (extra files first, the main file last, the last setting winning);
      - else pwquality's default of 8 (it never allows fewer than 6).
      - Without pwquality, it uses pam_unix's minlen, else 6.
    - It says what it read and where: "Minimum 8 (pwquality's default; no minlen set); at least 14 is expected". With directory sign-in in the rules it adds "directory accounts follow the directory's password policy"; the verdict is about local accounts.
    - Debian/Ubuntu read common-password. The Red Hat family reads system-auth and password-auth, judges the weaker of the two, and names both files.
    - A server not yet asked the new questions reads as before until its next read.

    How the agent reads ufw's and pwquality's files, which it has no reader for: Compass's own fixed matching rules run on those named files only, and the server answers with which rules matched, never the file's text. The password rules files are read line by line for each module and its minlen only. Custom checks still can't use this. ADR 0187 §8 has a dated Amended block.

    Calls made:
    - Loaded iptables rules pass even with ufw off ("rules loaded", as you kept it).
    - ufw set to yes passes whether or not its service runs.
    - Where pwquality is in use, pam_unix's own minimum isn't combined with it.
    - Rules held only in nftables can't be seen (osquery has no table for them); they count only when the nftables service is running, as today.

    Tested: checked with the agent's own osquery 5.24.1 on staging's Ubuntu and Rocky rigs, which judge "Minimum 6 (pam_unix's default; no pam_pwquality)" and "Minimum 8 (pwquality's default; no minlen set)". The matching rules were run against test files (ufw yes/no/commented/repeated/quoted; minlen 7 to 100, a non-number, an override), and against a copy of datadogmonitor's common-password. New tests cover ufw enabled, disabled, and not installed with nftables running; minlen on the line, in the settings file, and the default; pam_unix only; and directory sign-in. CI was green.

    To check: on staging after the deploy, CHB-18 on the two rig servers shows those notes. CHB-14 there still reads "No service manager (systemd) to ask", because they're containers. In production after release, datadogmonitor fails CHB-14 ("ufw is installed but disabled") and CHB-18 shows "Minimum 8 (pwquality's default; no minlen set)" with the directory accounts note.
- id: 01M8YC1822FCBFVM1YQSTBNWJH
  author: Steve Vine
  at: 2026-12-03T16:33:06.625989Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed** (staging half)

    Steps: Read now on both test servers. Rocky's previous read was 10:45, before this build.

    Seen:
    - Ubuntu CHB-18: "Minimum 6 (pam_unix's default; no pam_pwquality); at least 14 is expected".
    - Rocky CHB-18: "Minimum 8 (pwquality's default; no minlen set; from system-auth and password-auth); at least 14 is expected".
    - CHB-14 on both: "No service manager (systemd) to ask", as expected for containers.

    For you to look at in production after release: datadogmonitor's CHB-14 fails "ufw is installed but disabled", and CHB-18 reads "Minimum 8 (pwquality's default; no minlen set)" with the directory accounts note.

    File: ~/compass-uat/sprint-136/COM-2404/rig-configuration-checks.txt.
assignee: steve
label:
- bug
priority: medium
task_status: review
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