---
id: 01M8Q9GJ70AHG7WJXTT0VWVWS5
created: 2026-11-30T22:34:21.792641Z
updated: 2026-11-30T22:59:24.427631Z
type: task
title: Discovered software that is already in the company's Software is matched to it, never left awaiting a decision (Windows Server 2019 Datacentre vs SFT-1)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2328
sprint: sx39tkg
assignee: steve
label:
- bug
priority: medium
task_status: active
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