---
id: 01MACFB0590FPHS500WZMP4Y4K
created: 2026-12-21T14:15:55.817091Z
updated: 2026-12-22T10:53:20.382262Z
type: task
title: '[1.3] Automox''s vulnerabilities feed reads every server group, medium severity included, so third-party apps on servers are detected'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2660
sprint: shmmcvn
comments:
- id: 01MACJWHP366NJ6YYNVZG20GBN
  author: Steve Vine
  at: 2026-12-21T15:17:56.54731Z
  text: Track 2 (software and matching) — quick win. Built by the Track 2 builder started 21 Dec.
- id: 01MACNN9EB1FG524EYW7WYWTMJ
  author: Steve Vine
  at: 2026-12-21T16:06:24.459121Z
  text: |-
    Merged in PR #2649. Not on staging yet. The testing session does the one staging deploy for both tracks.

    What changed: a Collection feed's conditions can now say a field "matches" a pattern, with capitals ignored when the pattern says so. This means a feed can pick servers by operating system without knowing the names of the Automox groups they're in. The Feeds tab describes it as "<field> matches <pattern>".

    Steve needs to change the Automox server vulnerabilities feed: staging first, then production, after this is released.
    - Rename it to "Missing critical, high and medium patches (servers)".
    - Replace its reads with:

    [{"path": "/servergroups", "items": "", "params": {}, "limits": {"retry": true, "per_minute": 120},
      "then": {"as": "group", "path": "/servers?groupId={id}", "items": "", "on_forbidden": "skip",
        "choose": {"where": [{"any": [
          {"field": "os_name", "matches": "(?i)\\bserver\\b"},
          {"field": "os_family", "matches": "(?i)^linux$"}]}]},
        "then": {"as": "device", "path": "/servers/{id}/packages", "items": "", "on_forbidden": "skip",
          "choose": {"where": [
            {"field": "installed", "in": [false]},
            {"field": "severity", "matches": "(?i)^(critical|high|medium)$"}]}}}}]

    The mapping stays as it is. With these reads the feed takes every Windows Server and Linux machine in every group, and medium-severity patches as well as critical and high.

    Preview the feed before saving. The servers it newly covers, and anything it can't match to an asset (Unmatched), will show in that preview. I couldn't preview on production myself: preview only works on a saved feed, and saving would have changed production.
- id: 01MAEP4RKYEVBYCD4YJW7W0MYM
  author: Steve Vine
  at: 2026-12-22T10:53:20.382026Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Couldn't check the production feed change. The capability works.

    Steps and what I saw:
    - I changed the temporary Fake Automox feed's read of /servers to keep only items whose os_name matches (?i)\bWINDOWS 10 PRO\b.
    - The preview gave 1 item, E2E-LT-11 only. That confirms the match ignores capitals.
    - The Reads summary reads "Its level 2 follow-on read keeps only items where installed is false and severity matches (?i)^(critical|high|medium|low)$".
    - A server-OS pattern gave 0 items. That's only because the fake server has no packages and the preview samples the first group.
    - I deleted the feed afterwards.

    For Steve: apply the reads change to production's Automox feed after the release, and preview it before saving.

    Screenshots: ~/compass-uat/sprint-144/COM-2660/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Route stage 1: quick win.** Production settings only, no code.

**Why**
Third-party apps on Windows servers (browsers, Java, 7-Zip and so on) are judged only by inference today. Automox already detects missing updates for them on each machine, with CVEs: the Edge update on MPWXUniPrint carries 464. But the feed reads only the "Windows Servers" group, and only critical and high.

**Done when**
- The feed reads every Automox group that holds servers (Linux included, if any), not just "Windows Servers". Medium is included, matching the company's fix-by targets.
- The feed is previewed first; Steve agrees the counts before it goes live on production.
- The servers it newly covers are listed in a comment, with any server Automox reports that no technology asset matches (Unmatched).