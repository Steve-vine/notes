---
id: 01MBB2Q4TTHPMAW43QTM9JHDC6
created: 2027-01-02T11:31:49.722969Z
updated: 2027-01-02T15:49:22.240876Z
type: task
title: Applications and Datastores made of several things show a panel for each one
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2853
sprint: svc4rgm
comments:
- id: 01MBBEBYGC9S7ENZ0YD96CHQ5C
  author: Steve Vine
  at: 2027-01-02T14:55:25.70858Z
  text: 'Built and merged to main in PR #2825, with its full checks green. The component panels for Applications and Datastores are in. Not yet looked at in a browser: that happens on staging, once all three of this round''s tasks are deployed.'
- id: 01MBBHEQ60DD3BR4J8YV1PFS2X
  author: Steve Vine
  at: 2027-01-02T15:49:22.240707Z
  text: |-
    Pre-UAT on staging (affb9f40c): Passed for what the test company can show.

    - As E2E Admin A, opened AST-257, an Application made for this from two discovered CRM accounts: Components (2), a panel each with type, source, where and last seen. Specification says "2 components" and gives shared values once ("all 2"). The word Instances isn't on the page.
    - A one-component System (AST-70) has no Components panel.
    - Read through Polaris only, not seen on screen: Test Company's bstr-staging (AST-5) gives two servers as components, each with its own operating system, size and state.

    Couldn't check: web and function apps, databases, storage accounts and mixed types with real values, and the line that counts gone components. The test company has no cloud data. Steve: please look at an Application of several Azure apps in a company that has one.

    Screenshots: ~/compass-uat/svc4rgm/COM-2853/. AST-257 is left in E2E Test Company.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
## What's wrong

A System made of several machines shows a panel for each one on its Overview (**Instances (n)**, COM-2574). An Application or Datastore made of several things doesn't. Its one Specification runs all their values together: one component's runtime and web address come first and the others read as "other sources say", so nobody can tell which value belongs to which. The only list of what the asset is made of is History ▸ Seen by.

Found on production with an Application made of seven Azure web and function apps. An Application holding two virtual machines and two storage accounts has the same problem: the rule goes by the asset's kind, not by what is in it.

## What it should do

- An Application or Datastore with more than one live component shows a panel for each on Overview, under Specification, the way a System does.
- The panels are titled **Components (n)** on every kind of asset. A System's **Instances (n)** is renamed to match (Steve, 2 Jan), along with any other wording on screen that calls them instances.
- Each panel shows its name, its type (Web app, Function app, Virtual machine, Storage account…), source and state, where it is, last seen, and opens its record. The details suit what the component is:
  - **Web, function and container apps:** what it runs on (runtime or image), web address, whether the internet can reach it, HTTPS only, minimum TLS.
  - **Databases and storage:** engine and version, size or tier, encrypted, backups, whether the internet can reach it.
  - **Virtual machines:** as on a System today.
- A detail nothing reports is left out or reads Not known, as on a System.
- Components of different types can sit in one asset. Each shows its own type's details.
- Specification above keeps what belongs to the asset as a whole: how many components, and a line per source with where. What varies is shown one value per line with its count; a value they all share is shown once ("all 7"). Never comma-joined.
- A component that has gone isn't a panel: a quiet line counts them and History ▸ Seen by still lists them.
- An asset with one live component reads as it does now. Apart from the new wording, Systems don't change.

## Where (technical)

- `core/inventory_specification.py` `build()`: `_blocks(beneath)` is only called for `ContainerKind.system`. `_blocks` itself reads `SYSTEM_TILES` and keeps only resources of the one source that fills the tiles, so mixed types and sources need handling, with tiles picked by the resource's kind rather than the asset's.
- `app/frontend/src/inventory/Instances.tsx` (`InstancesPanel`, `InstanceTile`) and `instanceFacts.ts` (`instancesOf`): panels are laid out for machines (processor, memory, size). The panel title and its aria-label say "Instances"; check the gone line, Specification's count and the Patching tab for the same word. "Instance ID" and "Instance type" are the cloud's own terms and stay.
- Check what else treats an asset with blocks as several machines: the Patching line per panel, and the linked device rules (no likely devices, no Join a device).
- Pick details by general kind, never by naming a service (ADR 0147 §9).
- Update the "An asset of several machines shows each one" rule in `brief/information-architecture.md`, including the title.
- Likely changes the API (the specification block), so on the chain.

## Done when

- An Application of several web and function apps shows one panel each, with its own type, state, runtime or image and web address, and Specification no longer shows one app's values as the asset's.
- An Application holding virtual machines and storage accounts shows a panel for each, with details that suit each type.
- A Datastore of several databases shows a panel for each, with its own engine and version.
- The panels are titled Components (n) on Systems, Applications and Datastores, and nothing on screen still calls them instances.
- An asset with one component looks as it did, and so does every System apart from the wording.
- A gone component is counted in the quiet line and isn't a panel.
