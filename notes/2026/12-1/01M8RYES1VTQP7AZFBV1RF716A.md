---
id: 01M8RYES1VTQP7AZFBV1RF716A
created: 2026-12-01T13:59:37.787185Z
updated: 2026-12-02T01:16:41.397376Z
type: task
title: The server agent install script always installs the osquery version Compass currently names, so one saved script installs and upgrades; servers on an older version are shown
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2343
sprint: s5b5ggc
comments:
- id: 01M8RZDBZZS6YZQF8RZBV7H8D5
  author: Steve Vine
  at: 2026-12-01T14:16:20.223066Z
  text: |-
    Added to scope (Steve asked for an Automox-ready script, 1 Dec):
    - Automox may run worklets in 32-bit PowerShell, where $env:ProgramFiles is "C:\Program Files (x86)". The generated Windows script then never finds osquery (it reinstalls every run) and fails writing osquery.flags. Use $env:ProgramW6432 (falling back to ProgramFiles) for the osquery folder.
    - `#Requires -RunAsAdministrator` is only honoured when the code runs as a script file. Replace it with an explicit administrator check that stops with a clear message.
    - Wrap the Windows script so a failure exits 1 with the reason, and success exits 0 (tools like Automox read the exit code).
    - The Agent settings page also offers the script as an **Automox Worklet pair**: an Evaluation (exit 0 when osquery is at Compass's version, the joining code and flags are in place, and the service runs automatically; uses Win32_Service so it works on PowerShell 4 / Server 2012 R2) and the Remediation (the install script). Once the version is fetched at run time, Evaluation asks Compass for the version too.
    - Steve was given a hand-made pair today (version still pinned to 5.24.1), to replace once this ships.
- id: 01M8RZT97TQ2SG95JF0R2VQ1ZT
  author: Steve Vine
  at: 2026-12-01T14:23:23.386244Z
  text: |-
    Steve, 1 Dec: he is waiting for this before putting the agent into Automox (no interim script). The script he downloads from Compass becomes his permanent Automox worklet, so it must never need editing for an osquery upgrade. Only a change of joining code or agent address should mean downloading it again, and the Agent settings page should say exactly that.

    Added to Done when: a script downloaded before a (test) change of Compass's osquery version still installs and upgrades correctly afterwards, unedited, for both the Windows Evaluation/Remediation pair and the Linux script.
- id: 01M8RZZ9GJRJ39ZDNJWZ5FNKKV
  author: Steve Vine
  at: 2026-12-01T14:26:07.506561Z
  text: |-
    Added to scope (Steve asked what moving to a newer osquery looks like, 1 Dec). The process is: a task adopts the new version (version + packages + checksums), staging upgrades through its saved script, then a release to production when Steve says, and Automox upgrades every server unedited. Two gaps in that path:
    - **Fetch packages on deploy.** Today Compass fetches a package only when the first server asks for it, answering 503 "try again in a minute" until then, so Automox runs just after a release would fail once. Compass should fetch the named version's packages as part of the deploy (or at startup), so the first request after a release is served.
    - **Going back down.** If a version is rolled back (a revert and release), the script must install the older version over the newer one: on Windows uninstall then install (msiexec refuses a downgrade), on Linux allow the downgrade (dpkg with the older package, rpm --oldpackage). The server keeps its key either way. Done when also covers: a server on a newer osquery than Compass names is moved back to Compass's version by the same unedited script.
- id: 01M8SA0TSR0VQ8HM7FBKV7N352
  author: Steve Vine
  at: 2026-12-01T17:21:43.735859Z
  text: |-
    Built and merged: PR #2350 (886b85713 on main). No migration: the osquery version each server runs was already stored, and every server is now asked for it at each read.

    What people now see:
    - **One script, saved once, keeps working.** The downloaded Windows and Linux scripts hold no osquery version or checksum except in the opening comment: "Installs the osquery version Compass names when it runs (5.24.1 today). Run it again, by hand or on a schedule, to upgrade." Each run asks the agent address which version Compass names and its checksum, then downloads the package from the same address.
    - **The safety checks stay.** The checksum is checked before anything is installed, and on Windows the code signature too. A tampered download still stops.
    - **Going back down.** If a server runs a newer osquery than Compass names (after a rollback), the same script moves it back. On Windows the newer one is uninstalled first, keeping the server's key.
    - **Ready for Automox.** The Windows script works in 32-bit PowerShell, checks for an administrator itself, and exits 0, or 1 with the reason. It also works on PowerShell 4 / Server 2012 R2. The Agent settings page offers an **Automox worklet (Windows)** with **Evaluation code** and **Remediation code**. Evaluation checks the version, joining code, settings file, certificate file and that the service is automatic and running, and changes nothing.
    - **When to download again:** the Agent settings page says only when the joining code or agent address changes. It also says once that scripts downloaded before 1 December 2026 must be replaced, and that this is the last time.
    - **Servers on another version are shown.** The Agent settings page marks each **Agent out of date** and counts them. The asset's Patch level card says "Agent out of date: run the install script again. It runs osquery X; Compass names Y". Inventory ▸ Technology's Info column has an **Agent out of date** pill and filter. A server shows its new version at its next read (six-hourly, or within five minutes after Read now).
    - **Packages are ready right after a release.** Compass fetches the named version's packages when its workers start, and hourly after that. A script that runs while it's still fetching waits and retries for up to three minutes.

    Decisions: "out of date" means any version other than Compass's, including newer (the same script fixes both). ADR 0187 §4 has an Amended block.

    For Steve: PowerShell can't run on the build machine, so the Windows script and Evaluation were checked by their text only. Please run on a real Windows server before the Automox rollout:
    1. a fresh install
    2. a re-run on the current version
    3. Evaluation as an Automox worklet (32-bit)
    The Linux script ran for real in the Docker test. The "saved script survives a version change" check is covered by a test that switches Compass's version to 5.25.0 and back.
- id: 01M8T56GHNE92NV1HTGEHRTAT1
  author: Steve Vine
  at: 2026-12-02T01:16:41.397034Z
  text: |-
    Pre-UAT: **Passed, except** the run-the-script steps and "Agent out of date": Couldn't check (staging 958a8994e, E2E Admin A, E2E Test Company).

    - **The downloaded scripts: Passed.** I downloaded the Windows script, Linux script, Automox Evaluation and Remediation from Admin ▸ Integrations ▸ Server agent ▸ For a company. None holds a fixed osquery version or a checksum (no 64-character hash at all). The version appears only in the opening comment: "Installs the osquery version Compass names when it runs (5.24.1 today) … Run it again, by hand or on a schedule, to upgrade". Each asks /api/agent/downloads/<platform>/release for the version and sha256 at run time, then checks the package's checksum before installing ("The downloaded package's checksum is wrong: not installing").
      - The Windows script uses ProgramW6432 first, checks for an administrator itself, exits 0 or 1, and uninstalls a newer osquery first.
      - The Linux script uses rpm --oldpackage for a downgrade.
      - Evaluation uses Win32_Service.
      - Remediation is the same file as the Windows script.
    - **The page's wording: Passed.** It says to download again only when the joining code or agent address changes. It also says once that scripts downloaded before 1 December 2026 must be replaced and that this is the last time.
    - **Running a script, a re-run, a tampered download and a version change: Couldn't check.** There's no Windows host here, and the agent address only answers the allowed addresses. Steve: on a real Windows server, run (1) a fresh install, (2) a re-run on 5.24.1, and (3) Evaluation as a 32-bit Automox worklet, as the build comment asks.
    - **Agent out of date: Couldn't check.** All three E2E servers run 5.24.1. Status shows "Out of date: 0", and the Info filter offers "Agent out of date", but there's nothing to show.

    Downloaded copies (they carry E2E Test Company's staging joining code, mode 600): ~/compass-uat/sprint-136/COM-2343/. Screenshot of the page is in the same folder.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**On the chain** (the agent address answers which version and checksum to install: an agent API change). Amends ADR 0187 §4. Steve, 1 Dec, testing production.

## What's there now
- The Windows and Linux install scripts say "Run it again to upgrade", but each one has the osquery version (`$Version = '5.24.1'`) and that version's checksum **written into it** when it's downloaded from Compass.
- So a script saved in Automox, Group Policy or Intune upgrades nothing when run again. A server already on 5.24.1 matches the script's version and is left alone, even after a Compass release has moved to a newer osquery. Upgrading means downloading a fresh script and replacing it everywhere it's saved, and nothing says so.
- **It also breaks.** The download address always serves the package Compass names *now*. After Compass moves to a newer osquery, an old saved script run on a **new** server downloads the new package, compares it with the old checksum, and stops: "The downloaded package's checksum is wrong: not installing."

## What people see
- **One script, saved once, keeps working.** Each time it runs, the script asks the agent address which osquery version Compass names and that package's checksum, then downloads the package from the same address.
  - If the server already runs that version, it just rewrites the settings and restarts, as now.
  - If it runs an older version, or none, it installs or upgrades.
  - So "Run it again to upgrade" becomes true: Automox can run the same saved script on a schedule, and every server follows Compass's version.
- **The safety checks stay.** The checksum is checked before anything is installed, and on Windows the package's code signature too. The version and checksum come from the same Compass address, over the same verified connection as the package itself and the joining code.
- **The script's comments say exactly that**: "Installs the osquery version Compass names when it runs (5.24.1 today). Run it again, by hand or on a schedule, to upgrade." No version is written into the script except in that comment.
- **Scripts already saved** (Moneypenny's two servers' copy) keep working until Compass moves to a newer osquery. The Agent settings page says, once, to download the script again and replace the saved copy, and that this is the last time that's needed.
- **Servers on an older osquery are shown.** Each agent server's page shows the osquery version it runs. Where that's older than Compass's, it reads "Agent out of date: run the install script again". Inventory ▸ Technology's Info column (COM-2333) shows an **Agent out of date** pill. The Agent settings page counts how many servers are behind.
- Compass still chooses the osquery version only in a release, never by itself (ADR 0187 §1).

**Done when:** on staging, as E2E Admin A in E2E Test Company: the downloaded Windows and Linux scripts contain no fixed version or checksum apart from the comment; running a script installs the version Compass names; running it again on a server already on that version only refreshes its settings; a server reporting an older osquery shows "Agent out of date" on its page and as a pill in the Info column, and is counted on the Agent settings page; and a script whose download is tampered with still stops at the checksum. If the Windows test server on staging is parked (Server Agent - Phase 2), check the Linux script and say what Steve should run on a Windows server.