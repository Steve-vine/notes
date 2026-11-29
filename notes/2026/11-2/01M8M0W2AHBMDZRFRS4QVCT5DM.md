---
id: 01M8M0W2AHBMDZRFRS4QVCT5DM
created: 2026-11-29T16:05:38.257852Z
updated: 2026-11-29T17:50:30.874726Z
type: task
title: 'A failing configuration check raises a Misconfiguration vulnerability per server ("mpwxautomate: TLS 1.0 and 1.1 are on"), closed when the next read passes; the gap on the control stays as the company-wide picture'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2280
sprint: srsrrbg
assignee: steve
label:
- feature
priority: high
task_status: active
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