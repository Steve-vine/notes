---
id: 01MACFG6311P93JMHDC52DJ9PA
created: 2026-12-21T14:18:45.729405Z
updated: 2026-12-22T20:42:09.798694Z
type: task
title: '[6.3] Configuration baselines per kind of asset: a machine that falls short (not encrypted, no EDR, unsupported OS) is a finding in the register'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2681
sprint: shmmcvn
blocked_by:
- 01MACFBDW2BT6CN0J7SHQPCJXH
- 01MACFBVSDFDEJT3Q5VNJ05S6X
comments:
- id: 01MACJY896YZ4K9D1EXSTSGM39
  author: Steve Vine
  at: 2026-12-21T15:18:52.454614Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
- id: 01MADMT2AJHQQ859HAJ78WVRMS
  author: Steve Vine
  at: 2026-12-22T01:10:46.865876Z
  text: |-
    Built: PR #2672, stacked on #2671. Migration 1073_endpoint_baseline. It merges after the rest of the stack, once the dependency-scan fix (COM-2685) lets PRs through.

    What it does:
    - Vulnerabilities ▸ Settings ▸ Endpoint baseline: pick which workstation checks a company-owned device must pass. The choices are managed, meets device policy, encrypted, EDR, patched, supported operating system and reports in. None are picked to start.
    - A device that fails a picked check gets one Misconfiguration from "Endpoint baseline", for example "The device's disk isn't encrypted", with the reason, an owner and a fix-by date.
    - When the device passes, it closes as Fixed. When the check couldn't tell, it is left as it is.
    - It becomes No longer assessed when no source has seen the device lately, the device turned personal or went, or the check leaves the baseline.
    - The fleet checks' screens are unchanged.

    Settings: none for the release. You pick the checks when you want them.

    Calls I made:
    - The servers' baseline is the checks that already raise on them: Compass checks on technology assets, and the server agent's configuration checks (COM-2280). I added no new server settings.
    - Automatic updates is left out because no Devices feed answers it yet.
    - Starting severities: high for encrypted, EDR and supported OS; medium for managed, compliant and patched; low for reports in.
- id: 01MAEPA093E2NVXY977NZ9DWZ9
  author: Steve Vine
  at: 2026-12-22T10:56:12.067589Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed.

    Steps and what I saw:
    - Vulnerabilities ▸ Settings ▸ Endpoint baseline has its explanation ("… None to start") and seven checks, none ticked. Each says how it's raised:
      - Workstations are managed: "No MDM manages the device", medium
      - Workstations meet device policy
      - Workstation disks are encrypted: "The device's disk isn't encrypted", high
      - Workstations run EDR
      - Workstations are patched
      - Workstations run a supported operating system
      - Workstations report in
    - I ticked "Workstation disks are encrypted" and saved. It raised two Misconfigurations, source Endpoint baseline, Detected, owner E2E Admin A, fix-by 5 Jan 2027:
      - VUL-938 on DEV-994 · E2E-LT-05
      - VUL-939 on DEV-2137 · E2E-MAC-04
    - VUL-938 reads "E2E-LT-05 falls short of the company's endpoint baseline: Workstation disks are encrypted. Not encrypted: Fake Intune (staging test, COM-2502) · Devices." It has a recommendation.
    - Devices whose encryption answer is stale or unknown weren't raised, which is right.
    - I unticked it and saved. Within about a minute VUL-938 read "No longer assessed: the check was taken out of the endpoint baseline. Seen again, it reopens." The baseline is back to none ticked.

    Screenshots: ~/compass-uat/sprint-144/COM-2681/
- id: 01MAFQTY06VD3SP7MXMV6MR6NF
  author: Steve Vine
  at: 2026-12-22T20:42:09.79813Z
  text: |-
    Applied on staging Test Company 22 Dec: all seven Endpoint baseline checks ticked and saved in Vulnerabilities ▸ Settings, in the browser. No Polaris tool covers it.

    Raised: 882 Misconfigurations on endpoints in 7 issues, all source Endpoint baseline, owner Unassigned (Test Company sets no endpoint owner), 0 overdue:
    - The device has no working EDR: 114 (high, fix by 5 Jan)
    - Out of support OS: 27 (high)
    - Disk isn't encrypted: 2 (high)
    - Behind on patches: 473 (medium, fix by 21 Jan)
    - Doesn't meet device policy: 93 (medium)
    - No MDM manages the device: 38 (medium)
    - Hasn't reported in to every source: 135 (low, fix by 22 Mar)

    Screenshot: ~/compass-uat/sprint-144/staging-switch-on/04-register-devices-baseline.png
assignee: steve
label:
- feature
priority: low
task_status: review
---
**Route stage 6.** Needs [2.1] and [2.4]. Optional: the last piece of the "configuration" goal.

**Why**
Devices already have fleet checks (managed, compliant, encrypted, protected, patched), and servers have Compass checks (CHB-) from the agent. They live apart from the register, so a laptop with no EDR isn't tracked to a fix the way a vulnerability is.

**Done when**
- Each kind of asset has a baseline of desired settings, set per company. For example:
  - Endpoint: encrypted, managed, compliant, EDR protected, supported OS, automatic updates.
  - Server: agent reporting, backed up, patched within targets, supported OS.
- A machine that falls short gets a **Misconfiguration** finding with an owner and fix-by. It closes when the source says the setting is met, and turns Stale when the source goes stale ([1.1]).
- The existing fleet checks and Compass checks feed the baselines; nothing is lost from those screens.
- Aikido, AWS and Azure misconfigurations sit alongside them, as today.