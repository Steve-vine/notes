---
id: 01MACFF8PKZMX7DTFZVTYY2Q2A
created: 2026-12-21T14:18:15.635419Z
updated: 2026-12-22T10:55:51.455605Z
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
- id: 01MADMSPES8K1K6S5YZKZXVJTM
  author: Steve Vine
  at: 2026-12-22T01:10:34.713031Z
  text: |-
    Built: PR #2670, stacked on #2669. Migration 1072_benchmark_cases. It will be retargeted to main and merged once #2669 lands. Like the rest of the stack, that waits on the dependency-scan fix (COM-2685).

    What it does:
    - Vulnerabilities ▸ Coverage shows an agreement figure: how often Compass's own judgement agrees with the tools that check each product, product by product, with "N to look at" opening the disagreements.
    - On an inferred vulnerability marked False positive, "Keep as a benchmark case" files it as BMK-n. Where the person can decide the software map, it also records "not affected" for that advisory and product, so it never comes back anywhere.
    - The benchmark now includes the company's own cases. A change to the software map that would break a kept case is refused, and the refusal names the case.

    Settings: none.

    Calls I made:
    - Agreement compares Compass's Confirmed findings with every tool that covers the product on the machine. Possible findings count on neither side.
    - Withdrawing a "not affected" decision that a kept case relies on is refused.
- id: 01MAEP9C4Z566K9GMQCZWW9XQC
  author: Steve Vine
  at: 2026-12-22T10:55:51.455413Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Couldn't check "Keep as a benchmark case". The Agreement section is seen.

    Steps and what I saw:
    - Vulnerabilities ▸ Overview, under Coverage, has an "Agreement" section reading "Agreement shows here once a tool checks software Compass also judges". That's right for E2E today.
    - There are no inferred findings in E2E (raising them is off, and I didn't save it on), so there's no inferred false positive to "Keep as a benchmark case" from.
    - The benchmark tool is now in Polaris's list. I didn't run it.

    For Steve: after inference is on in production, mark an inferred false positive and keep it as a benchmark case. Agreement should fill once Automox's "What it checked" is mapped (COM-2671).

    Screenshots: ~/compass-uat/sprint-144/COM-2678/ (the coverage card screenshot shows Agreement)
assignee: steve
label:
- feature
priority: medium
task_status: review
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