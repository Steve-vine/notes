---
id: 01M9K01KJQMAM9EMY4HP6SAE80
created: 2026-12-11T16:47:38.583367Z
updated: 2026-12-11T16:47:50.430064Z
type: task
title: A Devices feed says which operating systems it covers, and "Workstations report in" expects a device only in the feeds that cover its system
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2534
sprint: sajrxtp
assignee: steve
label:
- bug
priority: high
task_status: active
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
- [ ] A Devices feed has a "Covers" setting (default All), on screen and through Polaris, saved without sending the feed for approval.
- [ ] "Workstations report in" expects a device only in feeds that cover its operating system. A device with no known system is expected in all of them.
- [ ] Tests: a Mac isn't expected in a Windows-only feed; a Windows PC isn't expected in a macOS-only feed; a feed left on All expects everything; a device with no operating system is expected in every feed; macOS spelt several ways counts as macOS.
- [ ] Staging: on the fake feeds, a narrowed feed stops being named in the check's items for devices outside it.
- [ ] Production, after release: set the four feeds as above. CHB-43 drops back to the devices genuinely missing from a tool that should have them.

## Notes
- Probably on the chain: it changes the feed API (a new field), and maybe a column.
- Separate, not in this task: Macs also fail "managed" and "compliant" on Entra ID's answers, which come from Intune. That's Jamf's compliance link with Intune, or a separate decision.