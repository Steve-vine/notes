---
id: 01MACFF8PKZMX7DTFZVTYY2Q2A
created: 2026-12-21T14:18:15.635419Z
updated: 2026-12-22T00:04:49.641928Z
type: task
title: '[5.3] A benchmark of real cases guards matching, and an agreement figure shows how often two sources say the same thing'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2678
sprint: shmmcvn
blocked_by:
- 01MACFCHYCVF5F8QXGTVZCDT18
comments:
- id: 01MACJY2GJWKA7NM1Y4BYK88V2
  author: Steve Vine
  at: 2026-12-21T15:18:46.546222Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
assignee: steve
label:
- feature
priority: medium
task_status: active
---
**Route stage 5: inference rebuilt.** Needs [3.2]. Start the case list early: it's the proof the rest works.

**Done when**
- A **benchmark** holds real cases with the right answer, each recorded once and kept. It starts with the 21 Dec findings:
  - the .NET SDK range catching runtimes;
  - SQL drivers versus the engine;
  - VS Code "1.0.150.0";
  - AnyConnect 5.x against 4.x fixes;
  - macOS 13–26 against 27 fixes;
  - Edge with IE/Flash advisories;
  - Windows 11 and CVE-2021-40449;
  - Zoom Android/iOS;
  - Nmap/Npcap;
  - Python 3.11.9150.0.
- Every change to the product map, the version table or the matching runs against the benchmark, and a change that breaks a case can't be applied.
- Where two sources assess the same asset and issue (Automox and inference; Version match and Defender), Compass reports how often they agree, per product, and lists the disagreements to look at.
- A finding marked False positive can become a benchmark case, and a correction at product level, in one step.
- The agreement figure is shown on the coverage view ([3.4]).