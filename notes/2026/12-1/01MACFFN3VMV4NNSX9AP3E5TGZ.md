---
id: 01MACFFN3VMV4NNSX9AP3E5TGZ
created: 2026-12-21T14:18:28.347344Z
updated: 2026-12-22T09:17:48.269466Z
type: task
title: '[6.1] Workstation vulnerabilities go live: Automox''s missing updates on every device come into the register as Detected'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2679
sprint: shmmcvn
blocked_by:
- 01MACFBDW2BT6CN0J7SHQPCJXH
- 01MACFD7N6SHRXD7ZV2YZFB6YB
- 01MACFCHYCVF5F8QXGTVZCDT18
- 01MACFCNASG2E62WM0MYQV9B2N
comments:
- id: 01MACJY3H39WM74ASRC6ZQ720J
  author: Steve Vine
  at: 2026-12-21T15:18:47.58721Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
- id: 01MADMSXQE4XSJZYR7MQ8H0EHW
  author: Steve Vine
  at: 2026-12-22T01:10:42.158559Z
  text: |-
    Built: PR #2671, stacked on #2670. No migration. It merges after #2669 and #2670, once the dependency-scan fix (COM-2685) lets PRs through.

    What it does: a Vulnerabilities feed can now say which device each finding is on, using a new Device slot. That slot takes the device's ID as the same service's Devices feed reads it.
    - A laptop's missing updates go on that laptop as Detected, with their CVEs and the update that fixes them.
    - A server's go on its technology asset.
    - Ignored in the tool: comes in Accepted.
    - Fixed in the tool: the next complete read closes it.
    - A device ID that no Devices feed knows waits on Unmatched.
    - The feed's preview shows "targets on a device the service names" and "findings on those devices", so you can agree the counts before it runs.

    Production settings for you to apply after the release (I changed nothing; the full JSON is in the PR description):
    1. Add a new Vulnerabilities feed on the Automox integration, "Missing updates (devices)":
       - Reads the same as the Windows Servers feed: groups, then servers, then packages. It takes the Devices feed's own list of device groups, so the Windows Servers group is left out.
       - Takes packages that are not installed and name a CVE, at every severity.
       - Mapping as the server feed, plus "device": {"from": "device.id"}. The target is the device's display name, then its name.
       - Fixed by: the KB, else the package's name.
       - Preview it, agree the counts, then approve.
    2. On the Automox Devices feed: set evidence to Checks machines, and add "covered": {"from": "packages", "fields": {"name": {"first": [{"from": "display_name"}, {"from": "name"}]}, "version": {"from": "version"}}}. Inference then steps back, app by app, wherever Automox checks.
    3. When you're ready, switch on Raise inferred findings in Vulnerabilities ▸ Settings, after its preview. Known-exploited CVEs on endpoints that nothing covers are then raised as Confirmed or Possible.

    Calls I made:
    - Only a certain match places a finding on a device: exactly one live device with that ID, in the same integration and account. A name alone never does.
    - The device feed takes every severity but only updates that name a CVE. The server feed keeps its critical-and-high choice.
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 6: device vulnerabilities live.** Needs [2.1], [3.1], [3.2] and [3.3]. Mostly settings: a feed, no service-specific code.

**Done when**
- An Automox vulnerabilities feed reads every device group (not only servers): missing updates with their CVEs, severity and fixing update, raised on each device as **Detected**. Ignored-in-Automox comes in as Accepted, as for servers today.
- Its coverage is declared ([3.1]), so inference steps back for every app Automox covers on that device and fills only the rest.
- The first run is previewed, and Steve agrees the counts and the explanation of the jump in figures before it applies on production.
- Inferred known-exploited CVEs on endpoints with nothing covering them are raised as Confirmed or Possible ([5.1]), most urgent first.
- When a workstation tool is added later (for example, Microsoft Defender Vulnerability Management), it's one more feed, and its findings join the same records as further sightings.