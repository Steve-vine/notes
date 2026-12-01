---
id: 01M8Q9GJ70AHG7WJXTT0VWVWS5
created: 2026-11-30T22:34:21.792641Z
updated: 2026-12-01T00:26:58.286382Z
type: task
title: Discovered software that is already in the company's Software is matched to it, never left awaiting a decision (Windows Server 2019 Datacentre vs SFT-1)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2328
sprint: sx39tkg
comments:
- id: 01M8QCMD9QZ15J2HNM59J8FY0J
  author: Steve Vine
  at: 2026-11-30T23:28:53.559475Z
  text: |-
    Built: PR #2341, on auto-merge (no migration; the published API is unchanged).

    What I found in production (read only, nothing changed): SFT-1 is "Windows Server · Datacenter · 2019", typed by hand and never matched to discovered software. The server agent's row is Windows Server / 2019 / Datacenter. Nothing ever compared discovered software with entries typed by hand, so it waited for a decision, while Add (which does compare) refused it.

    What people now see:
    - Discovered software that is the same product, edition and version as an entry already in the company's Software is matched to it at the next discovery read: it never sits under Awaiting a decision, and the server lists it as installed.
    - "The same" ignores word order, which field a word is in, case, spacing and British/American spelling (Datacentre/Datacenter, Centre/Center, Licence/License…). One rule, used by adding, editing, the CSV import and the automatic matching.
    - If something still waits and Add would duplicate an entry, the window says "This is SFT-1 · Windows Server Datacenter 2019" and offers Match to SFT-1, with no red error. If that entry is already matched to other discovered software, it says so instead.
    - Not matched automatically: a different edition (Standard vs Datacenter), an entry already matched to something else, or anything someone discarded.

    Production: mpwxautomate's entry should match SFT-1 at the server agent's first report after the release (within about 6 hours), or straight away with Read now on that server.

    Worth knowing: duplicates are now refused more widely. "Windows Server 2019" (all in the title) and "Windows Server" with version 2019 now count as the same, so the second is refused. Existing entries that are now duplicates of each other are left alone; if two existing entries share an identity, discovered software matching them keeps waiting for a person to choose.
- id: 01M8QFY7H0YRHFYEDS4X823NH8
  author: Steve Vine
  at: 2026-12-01T00:26:41.056097Z
  text: |-
    Pre-UAT: Passed (staging f301f597e, E2E Admin A, E2E Test Company).
    - Fallback: "Rocky Linux 9" (srv-rig-rocky) was awaiting a decision. Added SFT-34 by hand as "Linux Rocky" / version 9, then chose Add on the waiting item: a blue box (not a red error) said "This is SFT-34 · Linux Rocky 9 — It's already in the register…" with Match to SFT-34. Matched: the awaiting count went 62 → 61 and SFT-34 lists srv-rig-rocky as Discovered.
    - Automatic: added SFT-35 "UBUNTU 24.04" by hand, pressed Read now (00:15); when the servers reported (00:19) Ubuntu 24.04 left Awaiting a decision (60) on its own, and srv-rig-ubuntu's Installed software shows "SFT-35 UBUNTU 24.04 · Found by discovery".
    - A reworded duplicate typed by hand ("ROCKY linux", edition 9) is refused: "Linux Rocky 9 already exists in this company (SFT-34)".
    Left on staging: SFT-34 and SFT-35 in E2E Test Company (now matched to the test servers' operating systems, so they stay while discovery sees them).
    Screenshots: ~/compass-uat/sprint-135/COM-2328/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** unless the fix needs an API change (then on the chain). Steve, 30 Nov, found in production.

## What happened
A new server agent was added in production for **mpwxautomate**. Its software turned up **Windows Server 2019 Datacentre** under discovered software, awaiting a decision. Choosing to add it refused: "Windows Server Datacenter 2019 already exists in this company (SFT-1)".

The company already has that software: adding it gives the same product, edition and version as SFT-1 (Windows Server · Datacenter · 2019). Only the discovered name's word order and spelling differ ("2019 Datacentre" against "Datacenter 2019"). The step that decides what awaits a decision doesn't recognise them as the same, though adding it does.

## What people see
- Discovered software that comes out as the same product, edition and version as an existing piece of the company's Software is **matched to it** on its own, the same way an exact match is today. It never appears under awaiting decision, and the server shows it as installed (SFT-1 on mpwxautomate here).
- What counts as "the same" is one rule, used by both: whatever adding it would refuse as already existing is matched instead. Word order, case, spacing and spelling variants such as Datacentre/Datacenter and Centre/Center don't make it different.
- If something does still reach awaiting decision and **Add** would duplicate an existing one, the window doesn't stop at an error. It says which one it already is (e.g. "This is SFT-1 · Windows Server Datacenter 2019") and offers **Match to SFT-1**.
- Discovered software already sitting in awaiting decision that matches an existing entry is matched on the next read, or straight away when this ships, so production's Windows Server 2019 Datacentre for mpwxautomate clears without anyone touching it.

**Done when:** on staging, as E2E Admin A in E2E Test Company:
- Software discovered as "Windows Server 2019 Datacentre", while the company has "Windows Server Datacenter 2019", is matched to it and never awaits a decision; the server lists it as installed.
- A discovered name that would duplicate an existing one but somehow still awaits a decision offers "Match to SFT-n" rather than an error.
- After release, production's mpwxautomate entry is matched to SFT-1.