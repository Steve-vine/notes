---
id: 01M9K01KJQMAM9EMY4HP6SAE80
created: 2026-12-11T16:47:38.583367Z
updated: 2026-12-12T09:07:54.402714Z
type: task
title: A Devices feed says which operating systems it covers, and "Workstations report in" expects a device only in the feeds that cover its system
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2534
sprint: sajrxtp
comments:
- id: 01M9K3J4A16PHX67SDG9AB804H
  author: Steve Vine
  at: 2026-12-11T17:49:05.729255Z
  text: |-
    Merged in PR #2525 (d28edd7ff). It's on the chain: migration 1028_feed_covers adds feed.covers, empty meaning All.
    - Covers is a multi-select on a Devices feed's Settings, and a `covers` parameter on Polaris's add/update feed. The feed list shows it, with "all" when nothing is ticked. Ticking every system saves as All. Saving it keeps the feed approved.
    - Workstations report in expects a device only in feeds whose Covers includes its family.
      - The family comes from every source's operating-system name: windows, macos (mac…, os x, darwin), linux (ubuntu, debian, red hat, rhel, centos, rocky, alma, suse, fedora, amazon/oracle linux), ios (ios, ipados, ipad, iphone), android, chromeos.
      - A device with no family known is expected everywhere. A device whose sources disagree is expected wherever either family is covered. Entra ID is never narrowed.
      - A source fed by several feeds covers what any of them does.
    - Also considered (the task's last rule): Workstations have EDR's "No EDR has reported it" now names only the EDR feeds covering the device's system. If none covers it, it still fails and names them all.
    - ADR 0195 amended (2026-12-11, COM-2534).
    - Tests:
      - test_device_covers.py: 21 unit tests (16 spellings plus the expectation cases).
      - test_fleet_checks.py: narrowing through the API keeps the feeds approved and turns the check green; ticking every system brings the failures back.
      - FeedsTab.test.tsx.
      - Unit suite 5,625 passed.
    - CI: one rerun. The all-companies security page's speed test took 5.45 s against its 5 s limit while COM-2535's CI shared the runners. That page doesn't touch device code, and its query-count guard passed.
    Staging check to follow.
- id: 01M9K63D86QPGSV8XVXPT4HXNK
  author: Steve Vine
  at: 2026-12-11T18:33:29.094706Z
  text: |-
    Staging check: **Passed**. Staging is on 2e778eb90 and its deploy and Browser smoke were green. Run as E2E Admin A in E2E Test Company.
    1. Admin ▸ Integrations ▸ Fake SentinelOne ▸ Feeds ▸ Devices ▸ Settings: Covers is there, reading "All", with its help text.
    2. Picked macOS and saved. The feed stayed Live, "Approved by E2E Admin A on 10 Dec", with no return to approval.
    3. Reran CHB-43. It went from 1,117 to 1,115 of 1,125 failing.
       - E2E-LT-04 and the Windows E2E-LT-09 (Automox + Intune) no longer fail "Not in Fake SentinelOne · Devices".
       - E2E-LT-07's stale note dropped Fake SentinelOne.
       - CHB-40 still fails both with "No EDR has reported it: not in Fake SentinelOne", because no EDR covers Windows, so it falls back to naming every EDR feed.
    4. Cleared Covers back to All. Polaris's feed list reads `covers: "all"`, and the feed is still live and approved.
    Screenshot: ~/compass-uat/sajrxtp/COM-2534/. Production (set the four feeds) waits for the release.
- id: 01M9K6C7SSEZ7JVAA9C68MK31B
  author: Steve Vine
  at: 2026-12-11T18:38:18.425051Z
  text: |-
    Pre-UAT (testing session), 11 Dec 18:36, staging 2e778eb90, E2E Admin A in E2E Test Company: **Passed**.

    Checked from the other side of the coding session's macOS test, by narrowing to the system the test laptops do run.
    1. Admin ▸ Integrations ▸ Fake SentinelOne ▸ Feeds ▸ Devices: Covers offers Windows, macOS, Linux, iOS/iPadOS, Android and ChromeOS, placeholder All, with help text "Changing it doesn't need approval".
    2. Ticked **Windows** only and saved.
       - Polaris's feed list reads `covers: ["windows"]`.
       - State stays live, approved by E2E Admin A, with no return to approval.
    3. Ran CHB-43: 1,117 of 1,125 fail, the same as with All.
       - The Windows laptops are still expected in Fake SentinelOne. E2E-LT-04 and the Automox+Intune E2E-LT-09 still read "Not in Fake SentinelOne".
       - So narrowing to a device's own system takes nothing away. With macOS, the coding session saw them drop out (1,117 → 1,115). Between the two, a feed is expected exactly for the systems it covers.
    4. Cleared the pill and saved: back to `covers: "all"`, still live and approved.

    The staging Done-when stands as passed. Production waits for the release: Intune Windows/iOS/Android, Jamf macOS, Automox and SentinelOne Windows/macOS/Linux, then re-check CHB-43.
- id: 01M9MR4GX2J4YB815HBQ3B6T9Q
  author: Steve Vine
  at: 2026-12-12T09:07:54.402415Z
  text: |-
    Production, 12 Dec 09:07 UTC, on v0.44.0: **Passed**. Covers set through Polaris on the four feeds; each stayed live and approved.
    - Intune: Windows, iOS/iPadOS, Android
    - Jamf Pro: macOS
    - Automox and SentinelOne: Windows, macOS, Linux

    CHB-43 went from 1,133 of 1,133 failing (08:27) to **163 of 1,133**. No note names Jamf Pro for a PC or Intune for a Mac any more. The managed Macs pass, except MAC-00001, whose Automox agent last reported on 12 Nov.

    What the 163 are (counted by hand from the check's list):
    - 71 haven't been seen by any source since 11 Nov or earlier: stale records still inside the 90-day scope.
    - 92 have been seen since 12 Nov. Among those seen in December:
      - 14 fail only for "Not in SentinelOne": MP-10819, 14910, 29198, 32805, 35978, 47212, 50823, 62572, 66787, 70084, 76644, 81700, 82787, 96194.
      - 14 fail only for "Not in Automox": MP-02006, 02648, 16450, 22070, 53388, 58622, 62651, 63159, 66086, 72020, 76529, 77699, 86423, 94699.
      - MP-76450 is in neither.
      - 14 rows are known only to Entra ID.

    No gap raised: END.1 and VUM.1 aren't assessed for Moneypenny.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found 11 Dec 2026 on production, after COM-2532 added the Jamf Pro · Devices feed. Steve agreed the approach the same day.

## What's wrong
CHB-43 "Workstations report in" expects every workstation to appear in **every** Devices feed. That only works while every feed covers every kind of machine.
- Jamf Pro sees only Macs, and Intune sees Windows and phones, not Macs.
- Since Jamf was added, every Windows PC fails with "Not in Jamf Pro · Devices" and every Mac with "Not in Intune · Devices".
- The check went from 123 of 1,114 failing (11:27) to **1,136 of 1,136** (16:27). It's now meaningless. No gap has been raised yet, only because END.1 and VUM.1 aren't assessed for Moneypenny.

## What people see after this
- **A "Covers" setting on each Devices feed:** the operating systems it's meant to see. The choices are Windows, macOS, Linux, iOS/iPadOS, Android and ChromeOS, ticked as several. The default is **All**, so existing feeds are unchanged until someone narrows one. It's set on screen with the feed's other settings, and Polaris can set it (posture_add/update_collection_feed).
  - Changing it **doesn't** send the feed back for approval. It changes what's expected of devices, not what lands in the register.
- **"Workstations report in"** expects a device only in the feeds that cover its operating system. An item's note names only those feeds ("Not in Jamf Pro · Devices" for a Mac, never for a Windows PC).
- Moneypenny, once set:
  - Intune: Windows, iOS/iPadOS, Android
  - Jamf Pro: macOS
  - Automox: Windows, macOS, Linux
  - SentinelOne: Windows, macOS, Linux

## Rules
- **Which system a device runs** comes from its sources, grouped into families. Today the sources spell macOS as "MacOS", "MacMDM", "Mac 27.2.1" and macOS. Use the same grouping wherever Compass already tells Windows from the rest.
- **A device no source gives an operating system for** is expected in every feed, so nothing slips through for lack of an answer.
- **Only what's expected changes.** Joining and coverage answers are untouched: a Mac that does appear in Intune still joins its row, and Intune's answers still count for it.
- **General:** no service is named in code (ADR 0147 §9). The setting is configuration on the feed. Say in ADR 0195 (amendment) what a feed's coverage means for the checks.
- Consider whether any other workstation check that names sources should honour it too. CHB-43 is the one that's broken today.

## Done when
- [x] A Devices feed has a "Covers" setting (default All), on screen and through Polaris, saved without sending the feed for approval.
- [x] "Workstations report in" expects a device only in feeds that cover its operating system. A device with no known system is expected in all of them.
- [x] Tests: a Mac isn't expected in a Windows-only feed; a Windows PC isn't expected in a macOS-only feed; a feed left on All expects everything; a device with no operating system is expected in every feed; macOS spelt several ways counts as macOS.
- [ ] Staging: on the fake feeds, a narrowed feed stops being named in the check's items for devices outside it.
- [ ] Production, after release: set the four feeds as above. CHB-43 drops back to the devices genuinely missing from a tool that should have them.

## Notes
- Probably on the chain: it changes the feed API (a new field), and maybe a column.
- Separate, not in this task: Macs also fail "managed" and "compliant" on Entra ID's answers, which come from Intune. That's Jamf's compliance link with Intune, or a separate decision.