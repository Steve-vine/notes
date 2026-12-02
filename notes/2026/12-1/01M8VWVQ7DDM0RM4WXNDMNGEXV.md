---
id: 01M8VWVQ7DDM0RM4WXNDMNGEXV
created: 2026-12-02T17:29:28.045624Z
updated: 2026-12-02T17:29:33.054949Z
type: task
title: 'Discovered ▸ Software shows an operating system''s edition (e.g. "Windows Server 2022 Datacenter: Azure Edition"), so it can be matched to the right entry without adding it first'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2366
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**Independent** (likely no migration, so reproduce first). Found by Steve while testing production, 2 Dec.

## What happens now
Discovered ▸ Software lists one waiting operating system as just **"Windows Server 2022"** (found by the server agent, on 1 asset). The Software register already holds two 2022 entries: **Windows Server Datacenter 2022** (SFT-3) and **Windows Server Standard 2022** (SFT-4). The list doesn't say which edition this server runs, so there's no way to know which entry to match it to. The only way to see the edition is to **add** it, which creates a new entry, the wrong outcome. In this case the server runs **Datacenter: Azure Edition**.

## What Steve wants
- An operating system on Discovered ▸ Software shows its **edition** wherever the source reports one, e.g. "Windows Server 2022 Datacenter: Azure Edition". This applies to the list and to the row's details, on screen and through Polaris (the software suggestions list).
- If one row covers servers running different editions, show each edition with how many assets run it. Don't let one name hide the others.
- When matching, the suggested entry is the one whose edition fits (Datacenter → SFT-3, not Standard).
- Software rules can match on the edition through the name, so "Datacenter" in a rule's name condition works.

## Done when
- In E2E Test Company, an agent-reported Windows Server whose edition differs from the plain name shows that edition on Discovered ▸ Software before anyone adds it.
- Matching it offers the entry with the same edition.
- The Polaris suggestions list returns the edition too.