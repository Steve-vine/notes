---
id: 01M8M0W2AHBMDZRFRS4QVCT5DM
created: 2026-11-29T16:05:38.257852Z
updated: 2026-11-29T21:15:55.952448Z
type: task
title: 'A failing configuration check raises a Misconfiguration vulnerability per server ("mpwxautomate: TLS 1.0 and 1.1 are on"), closed when the next read passes; the gap on the control stays as the company-wide picture'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2280
sprint: srsrrbg
comments:
- id: 01M8M8B8ZMWNVZA1ZYARCR3AT3
  author: Steve Vine
  at: 2026-11-29T18:16:16.627979Z
  text: |-
    Built: PR #2290, merged to main (goes to staging with the sprint's deploy).

    What people now see:
    - Each server failing a configuration check gets one vulnerability for that check, kind Misconfiguration, source Server agent, on the server's asset. Its title names the server and what was seen ("mpwxautomate: TLS 1.0 and TLS 1.1 are on for the server's own services"); its details give the check and what was seen, its recommendation what the check expects; owner and fix-by date follow the register's usual rules by severity.
    - It closes as Fixed, confirmed by the server agent, when the server's next read passes the check, and only where the check actually judged that server. Couldn't tell leaves it as it was and never raises anything. Failing again reopens the same vulnerability. Accepted and False positive decisions stand.
    - A server excluded from the check raises nothing; excluding a server whose vulnerability is open closes it, saying "Excluded: <reason>".
    - Severities as you listed (High / Medium / Low). A company changes a check's severity on the check's Edit in Evidence Collection, and the check's page shows it. CHB-24 and CHB-25 never raise.
    - Vulnerabilities ▸ Settings has "Raise vulnerabilities from failing configuration checks", on by default; off raises nothing new and leaves what's already raised.
    - It runs after each server read and in the hourly check run, and straight after an exclusion or a change of severity.
    - The gap on the control stays as before, and now says that each failing server also has a Misconfiguration vulnerability in Vulnerabilities.

    Differs from the task:
    - The gap says the vulnerabilities exist rather than listing each one: the gap is written when the check first fails, before the vulnerabilities are raised, so a list in it would be empty or out of date.
    - A server that isn't under a technology asset has nowhere to put the vulnerability, so it raises nothing (as with Version match).
    - A check switched off for the company isn't judged, so it raises and closes nothing.
    - Custom server checks (COM-2253) don't exist yet; they can carry their own severity when they arrive.

    What Steve should look at on staging: mpwxautomate should get "TLS 1.0 and TLS 1.1 are on…" (Medium) and the system drive one (Medium); excluding CHB-13 for it with a reason should close the second, saying "Excluded: <your reason>". Also try changing a check's severity on its Edit and see the open vulnerability follow.
- id: 01M8MJM7NGD6VNVTQ5JPSBKQSC
  author: Steve Vine
  at: 2026-11-29T21:15:55.952242Z
  text: |-
    **Passed**, with one small defect logged: COM-2299 (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company)

    What I did and saw:
    - **Raised per failing server:** AST-71 (mpwxautomate) lists **VUL-82 "mpwxautomate.moneypenny.local: TLS 1.0 and TLS 1.1 are on for the server's own services"** (Medium) and **VUL-81 "…: The system drive (C:) isn't encrypted"** (Medium), plus VUL-88 for the extra administrator (High). Each is kind Misconfiguration, source Server agent. The details name the check (CHB-22) and what was seen; the recommendation says what the check expects; owner E2E Admin A; fix-by 27 Feb 2027 (High ones 30 days). The Linux servers have theirs too (SELinux/AppArmor, IP forwarding, extra administrator). CHB-24 raised nothing.
    - **Excluding closes it:** I excluded CHB-22 for mpwxautomate with a reason (rather than CHB-13, which works the same way). VUL-82 closed at once, reason "**Excluded: <my reason>**". The same happened to srv-rig-ubuntu's IP-forwarding one (VUL-87) when I excluded CHB-34 there.
    - **Checked again reopens it:** setting CHB-22 back to Checked reopened the same VUL-82 ("Reopened: seen again by Server agent"). No new vulnerability was made.
    - **Setting:** Vulnerabilities ▸ Settings has "Raise vulnerabilities from failing configuration checks", on, with the right wording. I didn't switch it off.
    - The check's page shows its "Vulnerability severity: Medium".

    Defect: **COM-2299**. When excluding closed VUL-82, its timeline also says "Fixed — confirmed by Server agent: it no longer sees it". That isn't true (the agent still sees TLS 1.0/1.1 on; a person excluded it), and an auditor would read it as proof of a fix.

    Not tried: changing a check's severity and seeing the open vulnerability follow.

    Screenshots: ~/compass-uat/133/COM-2280/ (ast71-vulnerabilities, vul82-closed-excluded, settings).
assignee: steve
label:
- feature
priority: high
task_status: review
---
**On the chain** (expected: a default severity per check, a vulnerability source, and settings). Steve decided on 29 Nov. Follows ADR 0188 §6 (Version match raising) and COM-2207 / COM-2210 / COM-2278. After COM-2278 (exclusions).

## Why
A failing configuration check raises one gap on its control for the company, naming the failing servers. Nothing reaches Vulnerabilities. Version match already raises missing security fixes per server there. A per-server Misconfiguration vulnerability gives someone a specific job on a specific machine, with an owner and a due date, beside that server's scanner and Version match findings.

## What people see
- **One vulnerability per failing check per server**, kind **Misconfiguration**, source **Server agent**:
  - title e.g. "mpwxautomate: TLS 1.0 and TLS 1.1 are on for the server's own services";
  - the check (CHB-22) and what was seen in its details, and what to change in its recommendation;
  - the register's usual owner and fix-by rules, by severity.
- **Lifecycle:**
  - **closed as Fixed** ("confirmed by the server agent") when the server's next read passes the check, and only for servers that reported;
  - **reopened** as the same vulnerability if it fails again;
  - **never raised** for a server Excluded from the check (COM-2278); excluding one that's open closes it as "Excluded: <reason>";
  - Accepted and False positive decisions stand, as for every source.
- **Severity:** each built-in check has a default, e.g.:
  - **High:** host firewall off, SMBv1 on, Guest enabled, Defender off or stale, an extra administrator, SSH root or password sign-in, an account with an empty password, a second user ID 0, telnet/rsh/TFTP/FTP running;
  - **Medium:** TLS 1.0/1.1 on, the Print Spooler on, no NLA for Remote Desktop, password length or lockout below the company's setting, disk not encrypted, neither SELinux nor AppArmor enforcing, IP forwarding on;
  - **Low:** audit daemon or time sync not running, address randomisation not full.

  Each company can change a check's severity in its settings on Evidence Collection. Custom server checks (COM-2253) carry their own.
- **Left out:**
  - **CHB-24** (security fixes within the company's days): those are already Version match vulnerabilities, one per CVE.
  - **CHB-25** (coverage): about the estate, not one server.
  - **Couldn't tell:** results never raise anything.
- **The gap stays:** the company-wide gap on the control remains as today, and lists the vulnerabilities raised for it.
- **Settings:** Vulnerabilities ▸ Settings gains **"Raise vulnerabilities from failing configuration checks"**, on by default, beside the exact-match setting. Switching it off raises nothing new and leaves those already raised.
- **Polaris:** "what's wrong with SRV01?" includes them, labelled as configuration.

## Notes (technical)
- **Same path as Version match:** `vulnerabilities.sources.ingest`, a new source `server_agent`, kind `misconfiguration`, `issue_key "check:CHB-22"` per target, so it's one issue per check per server and never meets a CVE issue. Closes only where the check judged the server.
- **When it runs:** after each server's checks are judged (the read), plus the existing hourly sweep.
- **Severity:** a per-check default in the check registry, a per-company override alongside the thresholds.

**Done when:** in CI:
- a failing check raises one Misconfiguration vulnerability per failing server at the check's severity;
- a pass closes it and a fail reopens it;
- an excluded server raises nothing and its open one closes;
- CHB-24 raises nothing;
- switching the setting off raises nothing new.

On staging, mpwxautomate gets "TLS 1.0 and TLS 1.1 are on" (Medium) and "system drive not encrypted" (Medium), and excluding CHB-13 with a reason closes the second.