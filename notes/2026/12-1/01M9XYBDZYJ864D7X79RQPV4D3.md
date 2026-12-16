---
id: 01M9XYBDZYJ864D7X79RQPV4D3
created: 2026-12-15T22:49:42.142405Z
updated: 2026-12-16T02:32:05.450418Z
type: task
title: 'Technology asset with several instances (e.g. Twingate Connectors): Overview shows each live instance in its own panel, not all of them merged into one Specification'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2574
sprint: szastez
blocked_by:
- 01M9XWVW2A4TZ1VA6SDTMSNFWY
comments:
- id: 01M9Y5DT9Q2QW60NN1A7ABBKCS
  author: Steve Vine
  at: 2026-12-16T00:53:20.311654Z
  text: |-
    Done — merged in PR #2564. Not on staging yet; it goes with the rest of the sprint.

    What people see on the Overview of a technology asset with more than one live instance (AST-183, or a cluster of agent servers):
    - **Specification** keeps only what belongs to the whole asset:
      - a summary line, e.g. "9 instances: 7 AWS (eu-west-2 · Production, us-east-1 · Production), 2 Azure (uksouth · CSP SoftCat)";
      - IP addresses a person entered;
      - Form;
      - make/model/serial where entered;
      - What it runs.
    - **Instances (n)** is under it: one compact panel per live instance, two to a row where there's room. Panels are sorted by name, then where, so same-named ones read apart. Each panel shows:
      - name, source and a Running / Stopped pill;
      - IP addresses, Where, Instance ID, Launched and Last seen;
      - its own OS, Processor, Memory and Size tiles;
      - Image, public address and installed software count where reported;
      - "Its record".
    - Agent servers get a panel each, with the agent's facts.
    - **Gone instances** aren't panels. A quiet line says "15 earlier instances are gone. See History ▸ Seen by", and History still lists them.
    - The asset's **IP addresses** come from live instances only. On the next read, discovery takes off addresses it added from a gone instance, unless a live one reports them too. A person's entries stay. This covers the record, the Technology list's IP column and search, and Polaris.
    - An asset with **one** live instance looks exactly as before.

    Worth a look on staging:
    - AST-183's gone instances' old addresses come off at the first read after deploy, not at deploy.
    - Gone instances stay attached (listed in History). Taking them off wasn't in scope.
    - Azure VMs report no instance ID, so their panels have no Instance ID line.
    - An agent-only cluster's summary reads "2 instances: 2 Server agent", which is accurate but stiff.
    - The two-to-a-row layout hasn't been seen in a real browser yet; I'll look in the pre-UAT pass.

    Checks: new backend integration tests (several instances across two clouds, gone ones left out, same names, Polaris; a gone instance's addresses come off while a live one's and a person's stay); unit suite 5,849 passed; front-end Specification tests (agent cluster, several sources, gone, same names, single instance unchanged); typecheck, lint, format clean; CI green. No API change.
- id: 01M9YB2MJAR46TNBTHGVMV0Q8E
  author: Steve Vine
  at: 2026-12-16T02:32:05.450126Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company): **Couldn't check the instance panels; single-instance Passed.**
    - An asset with one machine is unchanged: srv-rig-ubuntu (AST-69) shows one Specification as before (identity, IP address 10.42.0.18, tiles, details) and no Instances section.
    - **Couldn't check:** the summary line, the per-instance panels, "N earlier instances are gone", and gone instances' addresses coming off. No E2E asset has more than one live machine; E2E has no cloud connection and each agent server is its own asset. I didn't attach a second server to an asset, because that would change the test data other checks rely on.
    - Look on production after release: AST-183 Twingate Connectors should show 9 panels (2 Azure, 7 AWS) and "15 earlier instances are gone", and its IP addresses should drop to the live ones at the first read after deploy. The two-to-a-row layout hasn't been seen in a browser yet.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve testing Technology Assets, 15 Dec 2026.

## What's wrong
A technology asset made up of several machines merges them all into one **Specification** panel, which is unreadable. On production, **AST-183 Twingate Connectors** has **24** cloud records attached: 2 Azure VMs and 22 AWS instances. Only **9 are live**. The other 15 are AWS connectors replaced on 11–13 Dec (new instance IDs, same names), now **Gone**. All 24 are merged:
- **IP addresses:** one line of 24 addresses, including the 15 gone instances' old ones.
- **Single values:** State, Last seen, First seen and Where show one instance's value ("Running · from Azure", "uksouth · CSP SoftCat"), with the rest under "other sources say". First seen alone lists eight dates.
- **Tiles:** Operating system, Processor, Memory and Size show one value and hide the rest ("ubuntu", "Standard_B2s"). The per-server blocks below repeat the four tiles 24 times, gone ones included, many with the same long name.
- **Details:** "OS version and build: 22.04, other sources say 26.04, 24.04".
- **Last seen by:** 24 lines.

The same happens, at a smaller scale, to any asset grouping more than one machine: a SQL cluster, env-production-uk-pri, the Tailscale pair.

## What people see
On the Overview of a technology asset with **more than one live instance**:
- **Specification** keeps only what belongs to the asset as a whole: the values a person entered (Form, make / model / serial if entered, What it runs), and a summary line, **"9 instances: 7 AWS (eu-west-2 · Production, us-east-1 · Production), 2 Azure (uksouth · CSP SoftCat)"**.
- Under it, **Instances (9)**: one compact panel per **live** instance, two to a row on a wide screen. Each panel has:
  - **Title:** the instance's name, with its source (AWS / Azure / Server agent…) and state pill (Running, Stopped).
  - **Identity:** IP addresses, Where (region · account), Instance ID, Launched (first seen), Last seen.
  - **Tiles:** Operating system and version, Processor, Memory, Size (instance type), each from that instance alone.
  - **Details:** Image (name / description), Has a public address, and its installed software count where reported.
  - A link to its record (the discovered resource).
- The panels sort by name, then by where. Two instances with the same name (zone-a in two networks) read apart by their Where line.
- **Gone instances aren't shown as panels.** A quiet line under them reads "15 earlier instances are gone. See History ▸ Seen by", where they're listed with "Gone since" as now.
- The asset's **IP addresses** (the facts on the record, the Technology list's IP column and the IP filter) count **live instances only**. A gone instance's old addresses stop belonging to the asset, so a reused address isn't wrongly tied to it. They stay visible on the gone record in History.
- An asset with **one** live instance (most servers) looks exactly as now: one Specification panel.

## Done when
- [ ] On production, AST-183 shows Specification with the summary line, then 9 instance panels: 2 Azure (aspiring-flamingo, bipedal-sawfish) and 7 AWS. Each shows only its own IP, OS version, size and where, and the panel says "15 earlier instances are gone".
- [ ] AST-183's IP addresses list 9 addresses, not 24, on the page, in the Technology list and in Polaris.
- [ ] A single-instance asset (e.g. MPWXDataWH) is unchanged.
- [ ] A cluster of agent servers (e.g. MPWXSQLCLU01 if grouped) shows one panel per server, with the agent's facts (processor, memory, OS build, last read).
- [ ] Narrow screens: one panel per row.
- [ ] Polaris's technology asset tool gives the per-instance facts (the `tiles_per_server` it already returns, gone ones left out or marked).
- [ ] Tests: several live instances, several sources, gone instances left out, same-name instances, a single instance unchanged.

## Notes
- The read already returns one block per server (`specification.tiles_per_server`) and each resource's facts (`discovered_resources[].from_the_cloud.facts`, `gone_since`). The panels can likely be built front end only. Leaving gone instances' IPs off the asset is a back-end change to how the asset's addresses are gathered (`ip_addresses` with `from` / `last_seen`), and possibly the list's IP filter. If that changes the API's shape it joins **the chain**.
- Not in this task: whether gone instances should come off the asset by themselves after a while. They stay attached, out of sight on Overview. Worth a separate decision if Steve wants it.
- Code: `inventory/Specification.tsx` (COM-2526: identity, tiles "one block each where several servers of one source report", details, Last seen by), the Overview in `pages/ContainerDetailPage.tsx`, the specification builder in the backend (`core/inventory_reads.py` or wherever `specification` / `tiles_per_server` is assembled).
- Touches the Overview like COM-2567 and COM-2569. Build after those.
