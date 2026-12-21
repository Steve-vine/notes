---
id: 01MACFB0590FPHS500WZMP4Y4K
created: 2026-12-21T14:15:55.817091Z
updated: 2026-12-21T15:28:19.081247Z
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
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Route stage 1: quick win.** Production settings only, no code.

**Why**
Third-party apps on Windows servers (browsers, Java, 7-Zip and so on) are judged only by inference today. Automox already detects missing updates for them on each machine, with CVEs: the Edge update on MPWXUniPrint carries 464. But the feed reads only the "Windows Servers" group, and only critical and high.

**Done when**
- The feed reads every Automox group that holds servers (Linux included, if any), not just "Windows Servers". Medium is included, matching the company's fix-by targets.
- The feed is previewed first; Steve agrees the counts before it goes live on production.
- The servers it newly covers are listed in a comment, with any server Automox reports that no technology asset matches (Unmatched).