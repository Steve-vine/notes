---
id: 01MACFBQHJC28K6XDWA90AA42W
created: 2026-12-21T14:16:19.762852Z
updated: 2026-12-22T20:42:06.372636Z
type: task
title: '[2.3] Container images, code repositories and cloud accounts become assets by rule, so findings on them stop waiting on Unmatched'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2664
sprint: shmmcvn
blocked_by:
- 01MACFAAFNQ6W2B3B9PNZ7MK95
comments:
- id: 01MACJWNYBV47Y29XF0HVJTTW0
  author: Steve Vine
  at: 2026-12-21T15:18:00.906972Z
  text: Track 1 (asset register). Built by the Track 1 builder started 21 Dec.
- id: 01MAD3R0H09H91BCBRCV6PNH55
  author: Steve Vine
  at: 2026-12-21T20:12:33.696564Z
  text: Merged (#2659). Container images, code repositories and cloud accounts that a scanner reports now become assets of their own kind by an asset rule, instead of waiting on Discovered for someone to add them one at a time. Each rule says which kind of asset it makes and can be previewed first. People still add systems, applications and datastores by hand, and the CSV import offers only those three. Not on staging yet; that waits for the testing session's deploy.
- id: 01MAEP6FHVH53A1B65DZ9FC6RK
  author: Steve Vine
  at: 2026-12-22T10:54:16.634988Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed for what E2E can show. Couldn't check a rule actually making assets.

    Steps and what I saw:
    - Vulnerabilities ▸ Settings ▸ Asset rules has its text, "Propose rules" and "Add an asset rule".
    - Propose rules says "Nothing an asset rule could take is waiting on Unmatched". That's right: Unmatched holds only 2 Nessus hosts.
    - The Add an asset rule window has: Names like, From, Kind of target, Each becomes (Container image, Code repository, Cloud account, System, Application), Criticality, Owner and Business service.
      - A pattern of * alone is refused: "Give a name or part of one, or a source or kind: * alone would fit everything."
      - "e2e*" previews "Nothing waiting on Unmatched fits it now; new ones that fit get an asset as they arrive."
      - I cancelled without saving.
    - Technology assets ▸ Import CSV: the template's kind column offers only system | application | datastore.

    For Steve: on production, "Propose rules" against the Aikido and AWS/Azure targets waiting on Unmatched, and preview before saving. The Unmatched count should drop.

    Screenshots: ~/compass-uat/sprint-144/COM-2664/
- id: 01MAFQTTN4P0BCAE1N2EFDAG4M
  author: Steve Vine
  at: 2026-12-22T20:42:06.366526Z
  text: |-
    Applied on staging Test Company 22 Dec: four asset rules saved (owner, criticality and business service left unset):
    1. Aikido · Issues in code repositories → Code repository: 122 targets, 5,373 open findings, 122 assets.
    2. Aikido · Issues in containers → Container image: 12 targets, 0 open findings, 12 assets.
    3. Aikido · Issues in clouds → Cloud account: 25 targets, 4,850 open findings, 25 assets. Polaris proposed "System", but these are Aikido's AWS accounts and Azure subscriptions.
    4. Any source's cloud accounts (Aikido, no longer read) → Cloud account: 6 targets, 0 findings, 6 made. Their names match rule 3's accounts.
    - Not saved: Polaris's "AWS cloud resources → systems" (446 targets, 426 new systems with ID-like names). Cloud resources keep Discovered (ADR 0202 §4.2).
    - Unmatched: 846 targets / 10,918 findings before, 700 / 1,579 after. Some of that is the Automox server feed's new unmatched servers.
    - Technology assets went from 17 to 176. Look at: "technology_out_of_support" went from 15 to 174, so the new repositories, images and cloud accounts seem to count as out of support, while an asset's own Lifecycle reads Support "Not recorded". Also, the Aikido history arriving with them (fixed 14,841, accepted 7,941) lifted average days to fix to 191.
    - Polaris's save timed out each time, but every rule saved within a couple of minutes.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Route stage 2: one asset register.** Needs ADR [0.1]. On the chain.

**Why**
32,916 findings on 1,021 targets wait on Unmatched, with no owner and no fix-by date. Most are Aikido's code repositories, containers and clouds, plus AWS and Azure resources discovery didn't place.

**Done when**
- Rules (by source, kind of target, name pattern or tag) make an asset of the right kind for each target automatically: image, repository, cloud account or resource. Its owner, criticality and business service come from the rule.
- Placing a target by hand still works for exceptions. "Ignore this target" stays.
- Unmatched holds only targets no rule or person has placed, and the count drops accordingly.
- Polaris can propose the rules from the targets waiting, as it does for discovery rules.