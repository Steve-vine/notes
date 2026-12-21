---
id: 01MACFAW21DHQH01P4EHTMHE82
created: 2026-12-21T14:15:51.6174Z
updated: 2026-12-21T15:23:15.617429Z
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
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Route stage 1: quick win.** Production settings only, no code.

**What's wrong**
The Automox vulnerabilities feed titles every finding "{package} is not installed". For a third-party app that reads as if the app is missing. For example, VUL-47479 on MPWXUniPrint reads "Microsoft Edge is not installed", when it means the Edge update isn't.

**Done when**
The feed's title reads as a missing update: "Microsoft Edge: an update is not installed (version …)", or "The update for … is not installed". Existing records pick up the new wording on the next run. The feed is changed on staging first, then on production, with Steve's go-ahead.