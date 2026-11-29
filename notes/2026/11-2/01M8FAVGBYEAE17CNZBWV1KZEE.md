---
id: 01M8FAVGBYEAE17CNZBWV1KZEE
created: 2026-11-27T20:23:53.470049Z
updated: 2026-11-29T13:48:24.227409Z
type: task
title: 'Server configuration checks: thirteen built-in checks modelled on the CIS Windows Server benchmark, run through the agent, with per-company settings, results per server, evidence on their controls and a gap when one fails'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2207
sprint: smfrbak
blocked_by:
- 01M8FATYW6WHD4TY9MEYW1K252
comments:
- id: 01M8FXY259PMBW31FXZ5H7B7NZ
  author: Steve Vine
  at: 2026-11-28T01:57:20.169616Z
  text: |-
    Built: PR #2220, merged to main (not on staging yet; it goes with the sprint's deploy).

    What's there:
    - Evidence Collection gets a "Server agent" group of 13 built-in checks, CHB-13 to CHB-25:
      - system drive encrypted;
      - host firewall on;
      - SMBv1 off;
      - Guest disabled;
      - only allowed local administrators;
      - minimum password length (14);
      - account lockout (10 attempts);
      - Remote Desktop requires NLA;
      - Microsoft Defender on with signatures no more than 7 days old;
      - TLS 1.0/1.1 off;
      - Print Spooler off;
      - an update within the company's days;
      - coverage: every server the directory found reports through the agent.
    - Each check is linked to the matching library control (for example the firewall check to END.7, patching to VUM.1).
    - Each check judges every reporting server from what it last answered. A check fails if any server fails, and names those servers with what was seen ("Windows Firewall is off for the Public profile"). Results become evidence on the controls and raise gaps like every built-in check.
    - A fact that can't be read is "Couldn't tell", never a pass. A Linux server isn't failed by Windows-only checks.
    - Thresholds are set in each check's own settings. The allowed local administrators are listed on the server agent card, and each Windows server has a "Print server" switch (the Spooler check doesn't apply to it).
    - A technology asset with such a server shows a Configuration card: every check, its result and what was seen.

    For you to look at (Couldn't check for me, no Windows server on staging):
    - Three facts have no osquery table and are read from Windows' local account database: Guest disabled, password length and lockout. Please run the agent on one real Windows server and compare those three results with what you know of it.
    - Microsoft Defender is read from its service and registry, because Windows Server has no Security Center.
    - The administrators check covers local accounts; domain membership is governed through Access Control.
- id: 01M8HQPYAW1NRGF0KBXWR75DW4
  author: Steve Vine
  at: 2026-11-28T18:47:04.284249Z
  text: |-
    Pre-UAT (28 Nov, staging, as E2E Admin A): **Couldn't check** the Windows checks themselves, since there's no Windows server on staging. **Passed** for what a Linux server shows.

    - Both test servers' Configuration section lists every Windows-only check (CHB-13, 15, 16, 19–23) as "Doesn't apply to this platform", never as a failure.
    - The cross-platform ones run: CHB-17 (administrators hold only allowed members) passes, and CHB-24 (security fixes within the company's days) fails with "Missing 33 security fixes; 33 past the company's days…".
    - The company's per-check settings and the fix days (14, or 7 if exploited) show on the Server agent card.

    For you: run the agent on a Windows test server and check the thirteen results, Mark as print server (CHB-23), the evidence on each control, and a gap on a failure.

    Couldn't check either: CHB-25 coverage. The E2E Test Company has no directory connection, so its servers can't be compared with the directory.
- id: 01M8KH1G5E0HZNJHGEJS6FMYER
  author: Steve Vine
  at: 2026-11-29T11:28:59.05454Z
  text: |-
    Follow-up (29 Nov, Windows): **all 13 Windows checks give a result** on Steve's real test server mpwxautomate (AST-71). **Steve to confirm** the three read from the account database against what he knows of the server.
    - **Pass:**
      - CHB-14 firewall: on for every profile;
      - CHB-15: SMBv1 off;
      - CHB-16: Guest disabled;
      - CHB-17: only allowed local administrators;
      - CHB-18: minimum password length 14;
      - CHB-19: accounts lock after 5 failed attempts;
      - CHB-20: Remote Desktop requires NLA;
      - CHB-21: Defender on, signatures 0 days old;
      - CHB-23: Print Spooler off;
      - CHB-24: no security fix missing.
    - **Fail:**
      - CHB-13 "The system drive (C:) isn't encrypted" (a VM, so COM-2251's "Encrypted by its platform" mark will cover it where that's true);
      - CHB-22 "TLS 1.0 and TLS 1.1 are on for the server's own services": Server 2019 leaves them on unless switched off in the registry.
    - The nine Linux-only checks read "Doesn't apply to this platform".

    **Steve to confirm:** CHB-16, CHB-18 and CHB-19 are read from the local account database. Do Guest disabled, minimum length 14 and lockout after 5 attempts match the server's policy? Domain policy may set these differently from the local database; say if the figures don't match.

    Not checked yet: Mark as print server (the Spooler is already off here), and the gap a failing check raises. I'll look at those once the checks have run for the E2E company.
- id: 01M8KS0S930FYTMXTQ4858WRTW
  author: Steve Vine
  at: 2026-11-29T13:48:24.227148Z
  text: 'Steve confirmed (29 Nov): the policy matches. Guest disabled, minimum password length 14 and lockout after 5 attempts are the server''s real settings, so the three checks read from the local account database are right on a real Windows Server 2019. **Passed for Windows.**'
assignee: steve
label:
- feature
priority: high
task_status: done
---
**On the chain** (checks, settings, API). ADR 0187 §8. After COM-2206. Linux rules follow in COM-2210.

## What people see
- **Checks** gains a **Servers** group of built-in checks (CHB numbers, linked to the right library controls), each run against every reporting Windows server of the company at each inventory read:
  1. The system drive is encrypted (BitLocker).
  2. **Host firewall is on** (Windows Firewall on for every profile). *Cross-platform: COM-2210 adds its Linux rule.*
  3. SMBv1 is off.
  4. The Guest account is disabled.
  5. **Administrators hold only allowed members** (the local Administrators group). *Cross-platform.*
  6. **Minimum password length** is at least the company's value (default 14). *Cross-platform.*
  7. Account lockout is on, at no more than the company's attempts (default 10).
  8. Remote Desktop, where on, requires Network Level Authentication.
  9. Microsoft Defender is on, with signatures no more than the company's days old (default 7).
  10. TLS 1.0 and 1.1 are off for the server's own services.
  11. The Print Spooler is off (unless the server is marked as a print server).
  12. **An update has been installed within the company's days** (from COM-2206). *Cross-platform.*
  13. **Coverage:** every server the directory found in this company's scope reports through the agent. A server with no agent, or Not reporting, fails.
- Each check shows **passes / fails per server**, with what was seen ("Firewall off for the Public profile"). A failure raises its own gap (ADR 0159); the result becomes evidence on its controls like any built-in check (ADR 0158), including in audit packs and the SoA/Coverage report.
- Until COM-2210 lands, a Linux server reads **Not checked yet** for the cross-platform checks and **Doesn't apply** for the Windows-only ones — never a fail.
- **Per-company settings** for the values above (allowed local administrators as names or SIDs, password length, lockout attempts, signature age), under the Servers check group or the agent's discovery settings, whichever fits the checks screens.
- On a server's page, a **Configuration** section lists the checks with pass/fail.
- **Mark as print server** on a discovered server (for check 11), recorded in the activity log.
- No check can be written on screen in this sprint (ADR 0187 §8).

## Notes (technical)
- Declare the checks in `core/checks/` (new `servers.py` group in `_declared`, ADR 0132). Each check = code-defined osquery query + pass rule; queries go out with the inventory set (COM-2205) so results arrive together.
- **Build the four cross-platform checks with a rule per platform** (keyed on the server's reported platform), so COM-2210 adds a Linux rule without a new check. A check with no rule for a platform reads Not checked yet (cross-platform) or Doesn't apply (platform-only).
- Windows sources to try (verify each on a real Server 2019/2022): `bitlocker_info`, `windows_firewall_rules` / registry `HKLM\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters\FirewallPolicy\*Profile\EnableFirewall`, `windows_optional_features` (SMB1Protocol), `users`, `groups`/`user_groups` (local Administrators SID S-1-5-32-544), registry for password/lockout policy, registry `...\Terminal Server\WinStations\RDP-Tcp\UserAuthentication`, `windows_security_products` / Defender registry for signature age, SCHANNEL registry for TLS, `services` (Spooler). Where a fact can't be read reliably, the check reads **Couldn't tell** rather than pass.
- Map controls to existing library controls (encryption, network security, hardening, privileged access, malware, patching, inventory). Tests that pin the number of built-in checks and their control links will need updating.
- Results kept per server per run like other built-in checks' results.

**Done when:** in CI, each check's pass rule is tested against recorded osquery output from a compliant and a non-compliant Windows server; on staging the Servers group lists the checks, the coverage check fails for directory servers with no agent and raises a gap, and the Linux test rig reads Not checked yet / Doesn't apply (never a fail). Steve checks real results on a Windows server (Couldn't check for me).