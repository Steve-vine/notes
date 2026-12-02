---
id: 01M8VWVQ7DDM0RM4WXNDMNGEXV
created: 2026-12-02T17:29:28.045624Z
updated: 2026-12-02T19:24:49.715551Z
type: task
title: 'Discovered ▸ Software shows an operating system''s edition, and automatic matching respects it (e.g. "Windows Server 2022 Datacenter: Azure Edition"; a Standard server is never filed under Datacenter)'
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

**It also files servers under the wrong edition (added 2 Dec).** The agent's "Windows Server 2019" (three servers) was filed **automatically** under **Windows Server Datacenter 2019 (SFT-1)**, because that entry is matched to discovery as plain "Windows Server 2019". Two of the servers are Datacenter, but **mpwxaadc reports "Microsoft Windows Server 2019 Standard"**. It belongs under **Windows Server Standard 2019 (SFT-5)**, yet it's counted as a Datacenter licence and listed as deployed on SFT-1. Support dates happen to match for the two 2019 editions, but licence counts and the register's picture of the estate are wrong. A future edition with different dates would get the wrong support too.

## What Steve wants
- An operating system on Discovered ▸ Software shows its **edition** wherever the source reports one, e.g. "Windows Server 2022 Datacenter: Azure Edition". This applies to the list and to the row's details, on screen and through Polaris (the software suggestions list).
- If one row covers servers running different editions, show each edition with how many assets run it. Don't let one name hide the others.
- When matching, the suggested entry is the one whose edition fits (Datacenter → SFT-3, not Standard).
- **Automatic matching takes the edition into account.** A server reporting Standard is filed under the Standard entry, never the Datacenter one. Where the register has no entry for that edition, it waits on Discovered ▸ Software instead of being filed under another edition.
- Software rules can match on the edition through the name, so "Datacenter" in a rule's name condition works.
- After the fix, mpwxaadc in production moves from SFT-1 to SFT-5. Say how existing wrong filings are put right (re-filed automatically, or shown for a person to fix).

## Done when
- In E2E Test Company, an agent-reported Windows Server whose edition differs from the plain name shows that edition on Discovered ▸ Software before anyone adds it.
- Matching it offers the entry with the same edition.
- With Datacenter and Standard entries for the same version, a Standard server and a Datacenter server are each filed automatically under their own edition.
- The Polaris suggestions list returns the edition too.