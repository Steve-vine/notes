---
id: 01MACFD7N6SHRXD7ZV2YZFB6YB
created: 2026-12-21T14:17:09.03086Z
updated: 2026-12-22T20:41:53.792192Z
type: task
title: '[3.1] A feed says what kind of evidence it gives and what it covered on each machine, as settings'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2671
sprint: shmmcvn
blocked_by:
- 01MACFAJBEV8FP9054MA8JM8SF
comments:
- id: 01MACJXM38MAEPA336211MV4SF
  author: Steve Vine
  at: 2026-12-21T15:18:31.78455Z
  text: Track 2 (software and matching), once COM-2662 and COM-2663 from Track 1 are on main. Built by the Track 2 builder started 21 Dec.
- id: 01MADA5CQQ0FVDBR8FSFBNJN6K
  author: Steve Vine
  at: 2026-12-21T22:04:43.639797Z
  text: |-
    Merged: PR #2662 (e19d8e595). Migration 1067_feed_evidence_coverage.

    What changed
    - Every Collection feed now says what kind of evidence it gives, as settings on its form: it checks machines, lists software, or both. Feeds that already raise vulnerabilities start as "checks machines".
    - A Devices feed can also say what it checked on each machine ("What it checked"). On a device's Software tab, each app then shows which detecting sources looked at it there.
    - A vulnerability's Sources card, a feed's list and Polaris all show each source's kind of evidence.

    Staging/production change for Steve (I haven't changed any settings myself)
    - Automox ▸ the Devices feed: set Evidence to both "checks machines" and "lists software". Then map the new "What it checked" slot from the device's packages list (every package, installed or not), with the fields name and version. Preview it before saving.
    - Nothing else needs changing. Until a feed is marked "lists software" without "checks machines", nothing reads differently.
- id: 01MAEP7Q5HZ0QT9HWWKGBSWVH8
  author: Steve Vine
  at: 2026-12-22T10:54:57.201346Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Couldn't check the per-app "What it checked" on a device. The settings work.

    Steps and what I saw:
    - In the temporary (never approved, deleted) Fake Automox Vulnerabilities feed window:
      - The Evidence setting defaults to "Checks machines", with its explanation.
      - The feed's Devices area has the "What it checked" (covered) slot.
    - Fake Automox's real Devices feed has no covered slot mapped, so no device's Software tab can show what a tool checked. I left that feed unchanged.

    For Steve: after the release, set Evidence and map "What it checked" on production's Automox Devices feed. Then open a device's Software tab and see which apps Automox checks.

    Screenshots: ~/compass-uat/sprint-144/COM-2671/
- id: 01MAFQTEC092YBKQPY6P4XFWAN
  author: Steve Vine
  at: 2026-12-22T20:41:53.791658Z
  text: |-
    Applied on staging Test Company 22 Dec: the Automox Devices feed's Evidence is now "checks machines" and "lists software", and "What it checked" is mapped from each device's packages (name, version). Nothing else changed.

    - Preview (sample, 4 of 18 groups): 21 items, 21 mapped, 21 updated, 0 new, 0 gone. Each sampled device carried 91 to 128 checked programs.
    - NOT LIVE YET: the change sent the feed back to "Waiting for approval" and I couldn't approve it (auto mode blocked approving as an oversight step). Steve: approve it on Admin ▸ Integrations ▸ Automox ▸ Feeds. Until then Automox device data stays as last read (01:09 today).
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 3: evidence and coverage.** Needs ADR [0.2]. On the chain.

**Why**
Compass can't tell whether a detecting source has nothing to report about Chrome on a laptop because Chrome is up to date, or because it never looks at Chrome. Without that, inference can't step back where a real check exists.

**Done when**
- A Collection feed (and each built-in source: AWS, Azure, Nessus, Version match) declares its evidence as a setting: **checks machines** or **lists software**.
- A detecting feed can map **what it covered** on each machine from the service's own data. For example, the packages Automox lists on a device, installed or not, or the software Defender assessed. This is a general capability of the Collection language (ADR 0148), with no code that knows a service; the ADR 0147 §9 test still passes.
- For any asset and product, Compass can say which detecting sources covered it and when they last read it.
- The Automox Devices feed is set up this way on staging, as the first example.