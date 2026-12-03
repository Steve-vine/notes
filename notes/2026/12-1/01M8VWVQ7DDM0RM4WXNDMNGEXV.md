---
id: 01M8VWVQ7DDM0RM4WXNDMNGEXV
created: 2026-12-02T17:29:28.045624Z
updated: 2026-12-03T02:51:16.981751Z
type: task
title: 'Discovered ▸ Software shows an operating system''s edition, and automatic matching respects it (e.g. "Windows Server 2022 Datacenter: Azure Edition"; a Standard server is never filed under Datacenter)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2366
sprint: s5b5ggc
comments:
- id: 01M8WG56VYDKXKTM6C2RWVZVPG
  author: Steve Vine
  at: 2026-12-02T23:06:41.918669Z
  text: |-
    Merged: PR #2380 (67ab5ab4b), 2 Dec 23:05. No migration (each server's next read writes its new row). ADR 0114 and ADR 0192 each have a dated amendment.

    What people now see
    - Discovered ▸ Software names an operating system with its Windows Server edition, e.g. "Windows Server 2022 Datacenter: Azure Edition", "Windows Server 2019 Standard", in the list and the row's details, before anyone adds it. The edition comes from what the server reports about itself (server agent, a cloud agent, or the directory).
    - Standard and Datacenter servers of the same release are separate rows. Where one row's servers report more than one edition, it shows each with a count ("Editions: Datacenter on 2 · Datacenter, Server Core on 1").
    - Automatic filing only goes to the entry with the same product, version and edition; a Standard server is never filed under Datacenter. With no entry for that edition, it waits on Discovered ▸ Software.
    - "It is already here" opens with the same-edition entry chosen ("Suggested: SFT-3 Windows Server Datacenter 2022, the same edition"); failing that, the entry whose edition is part of the server's (Datacenter for Datacenter: Azure Edition). Never a different edition.
    - Polaris's software suggestions return each row's edition, per-edition counts and the likely entry.
    - A software rule's name condition sees the edition ("contains Datacenter" picks up Datacenter servers only); existing rules on the plain name still match.
    - Existing wrong filings are corrected automatically, once no server reports the old row any more, so no deployment is lost in between.

    Production after the deploy: once the three agent servers have each reported again, SFT-1 keeps the two Datacenter servers and mpwxaadc moves to SFT-5 (Windows Server Standard 2019). SFT-3 keeps the Datacenter: Azure Edition server Steve matched today.

    For Steve to confirm
    - Because your SFT-3 match is carried forward, a future Datacenter: Azure Edition server will count under SFT-3. If you'd rather Azure Edition stayed separate, Undo on SFT-3 and add an Azure Edition entry.
    - Server Core isn't treated as an edition: adding now gives "Datacenter", not "Datacenter, Server Core".
    - Editions come only from what a server reports about itself, not cloud image names (those can say "Standard" about SQL Server). A server that names no edition keeps the plain release row.
    - Support dates are the same for every edition of a release.
- id: 01M8WX0E3NZEN9EF79MBJYAXD4
  author: Steve Vine
  at: 2026-12-03T02:51:16.981548Z
  text: |-
    Pre-UAT: **Couldn't check** most of it. Staging has no waiting Windows Server row and no Standard-edition agent server. Staging 89428eb1b, E2E Test Company, as E2E Admin A. 3 Dec ~02:46.

    What I could see
    - Discovered ▸ Software ▸ In Inventory, type Operating system: the agent's Windows row reads **"Windows Server 2019 Datacenter"**, not the plain release. Opening it shows "Counts as SFT-33 Windows Server Datacenter 2019", and the server row reads "mpwxautomate.moneypenny.local · Datacenter 10.0.17763.9487". AST-71's Software tab says the same ("Found by discovery · Datacenter 10.0.17763.9487").
    - Polaris's software suggestions (In Inventory) return the row as "Windows Server 2019 Datacenter", counted as SFT-33.

    Couldn't check
    - An edition shown on a row **awaiting a decision**, before anyone adds it: there are no waiting operating systems in E2E Test Company.
    - "It is already here" offering the same-edition entry.
    - A Standard server and a Datacenter server each filed under their own edition: the only Windows agent server on staging is mpwxautomate (Datacenter). Also Polaris's per-edition counts and likely entry on a waiting row.
    - Steve: in production, after the agent servers report again, check that mpwxaadc has moved from SFT-1 to SFT-5 (Windows Server Standard 2019), and that a waiting Windows row names its edition.

    Screenshot: ~/compass-uat/sprint-136/COM-2366/
assignee: steve
label:
- improvement
priority: medium
task_status: review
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