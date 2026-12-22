---
id: 01MACFAW21DHQH01P4EHTMHE82
created: 2026-12-21T14:15:51.6174Z
updated: 2026-12-22T20:41:42.493676Z
type: task
title: '[1.2] Automox findings say the update isn''t installed, not the software ("Microsoft Edge is not installed")'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2659
sprint: shmmcvn
comments:
- id: 01MACJWGSZK2MYF1SKAFE2WPSS
  author: Steve Vine
  at: 2026-12-21T15:17:55.647702Z
  text: Track 2 (software and matching) — quick win. Built by the Track 2 builder started 21 Dec.
- id: 01MACN2PAEEF01Z70B1MB6S3F2
  author: Steve Vine
  at: 2026-12-21T15:56:15.054022Z
  text: |-
    Merged in PR #2648 (0a938b2f5). Not on staging yet. The testing session does the one staging deploy for both tracks.

    What changed: when a Collection feed's mapping joins several values, it can now say "only if every part is there". If a part is missing, the title falls back to the next wording instead of coming out half-finished. Before this, an Automox patch with no KB number came out as "is not installed" on its own.

    The wording itself is feed configuration. Steve needs to make this change on the Automox feed "Missing critical and high patches (Windows Servers group)": staging first, then production, after this is released. Replace the Title slot with:

    {"first": [
      {"join": [{"first": [{"from": "display_name"}, {"from": "name"}], "extract": "^(.*KB\\d+.*)$"}, {"value": " is not installed"}], "with": "", "every": true},
      {"join": [{"first": [{"from": "display_name"}, {"from": "name"}]}, {"value": ": an update is not installed (version "}, {"from": "version"}, {"value": ")"}], "with": "", "every": true},
      {"join": [{"first": [{"from": "display_name"}, {"from": "name"}]}, {"value": ": an update is not installed"}], "with": ""}
    ]}

    How the titles will read:
    - A KB update reads "<update name with KB…> is not installed".
    - Any other update reads "<name>: an update is not installed (version x)".
    - An update with no version reads "<name>: an update is not installed".

    Open vulnerabilities pick up the new title at the feed's next run. Closed ones, and titles a person edited, keep theirs. Preview the feed before saving.
- id: 01MAEP4K677SSDVEJXZ5G6WZ11
  author: Steve Vine
  at: 2026-12-22T10:53:14.823731Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Couldn't check the production feed change. The title wording works.

    Steps and what I saw:
    - On Fake Automox I added a temporary Vulnerabilities feed for missing updates, using this task's title rule. I never approved it and deleted it afterwards.
    - Its preview read 9 items, 9 mapped.
    - Titles read as intended:
      - A KB update: "… (KB5046633) is not installed".
      - An update with no version from the service falls back to the next wording: "Microsoft Edge 131.0.2903.112: an update is not installed".

    For Steve: apply the title change to production's Automox feed after the release, and look at a few titles in its preview.

    Screenshots: ~/compass-uat/sprint-144/COM-2659/
- id: 01MAFQT3AXPH5YH75SYPA73M2N
  author: Steve Vine
  at: 2026-12-22T20:41:42.493252Z
  text: |-
    Applied on staging Test Company 22 Dec: the Automox server feed's Title slot now uses this task's three wordings (saved together with COM-2660's change, same feed).

    - Preview (sample, 4 of 33 groups): 9 items, 9 mapped. Every sampled title was a KB update and read "<update name> (KBnnnnnnn) is not installed", as intended.
    - Approved on screen and run once: applied, 1,131 items mapped.
    - The new devices feed (COM-2679) uses the same wording; its preview showed the non-KB form, e.g. "Microsoft Edge: an update is not installed (version 157.0.4341.57)" and "macOS 27.3.1: an update is not installed (version 27.3.1)".
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Route stage 1: quick win.** Production settings only, no code.

**What's wrong**
The Automox vulnerabilities feed titles every finding "{package} is not installed". For a third-party app that reads as if the app is missing. For example, VUL-47479 on MPWXUniPrint reads "Microsoft Edge is not installed", when it means the Edge update isn't.

**Done when**
The feed's title reads as a missing update: "Microsoft Edge: an update is not installed (version …)", or "The update for … is not installed". Existing records pick up the new wording on the next run. The feed is changed on staging first, then on production, with Steve's go-ahead.