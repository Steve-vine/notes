---
id: 01MACFC0M1EH30W1R6J1VDVK4F
created: 2026-12-21T14:16:29.057475Z
updated: 2026-12-21T20:12:43.189398Z
type: task
title: '[2.5] Every asset shows its sources as pills: what each provides, when it last saw the asset, and whether it''s current, stale or broken'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2666
sprint: shmmcvn
blocked_by:
- 01MACFAQYNBA0TB2Y1JSV75RXQ
comments:
- id: 01MACJWX6J5NBRRQ5SX49XPT71
  author: Steve Vine
  at: 2026-12-21T15:18:08.338643Z
  text: Track 1 (asset register) — last of the track. Built by the Track 1 builder started 21 Dec.
assignee: steve
label:
- feature
priority: high
task_status: active
---
**Route stage 2: one asset register.** Builds on [1.1]. Can start before the ADRs: it's display only, extending what Devices already shows.

**Done when**
- Technology assets, devices and Software entries show one pill per source (Intune, Automox, SentinelOne, Jamf, server agent, AWS, Azure, Nessus, Aikido, directory…). Each pill shows:
  - **What the source provides:** inventory, installed software, patches, detected vulnerabilities or settings.
  - **When it last saw the asset.**
  - **Its state:** green for current, amber for stale (past the expiry in [1.1]), red when the feed is broken.
- Under the pills, a one-line **coverage verdict**. For example: "Vulnerabilities: OS checked exactly (Version match); apps detected by Automox; 3 apps inferred; no network scan". Or, where nothing detects: "Vulnerabilities: inferred only".
- Lists can filter by source, "no detecting source" and "stale source".
- Polaris's asset tools give the same sources and verdict.