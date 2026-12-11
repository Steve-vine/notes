---
id: 01M9H5CPTEDQB829ZG80ZSPKAZ
created: 2026-12-10T23:42:36.366606Z
updated: 2026-12-11T00:52:18.014417Z
type: task
title: 'Specification: the operating system recorded on the asset fills its Operating system tile'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2529
sprint: sb9n123
comments:
- id: 01M9H9C8YEYYRMCVAD5NEG46ZH
  author: Steve Vine
  at: 2026-12-11T00:52:16.462067Z
  text: |-
    PR #2521 merged (6e0ca27bd). The first CI run failed 3 unrelated date tests because it ran across midnight UTC; the re-run was green.
    Pre-UAT: PASSED on staging 6e0ca27bd (run 48682254408, Browser smoke green), E2E Test Company, 11 Dec ~00:35 GMT. Screenshot in ~/compass-uat/sb9n123/COM-2529/.
    - Done when 1, kept from the Entra device: AST-64's Operating system tile reads "Windows 11 Pro 26H2 · Mainstream support · from its Entra ID device". Before the fix it read Not known.
    - Done when 1, entered by a person: AST-35 "VM with Windows Server 2019" reads "E2E 1736 Windows Server 2019", from Entered, in Polaris's read. Before the fix it read Not known.
    - Done when 3: AST-71, the agent server, is unchanged: "Microsoft Windows Server 2019 Datacenter", from the agent. Its Windows Server entry was found by discovery, not typed, so the agent still fills it.
    - Done when 4: Polaris's asset read gives the same value and source. The portal uses the same rows (COM-2526's pre-UAT).
    - Done when 2 (two operating systems → "and 1 more"): Couldn't check, as no E2E asset has two. Covered by a new integration test.
    Checks: ruff and mypy clean; unit 5,591 passed; integration: the Specification suite 12 passed (3 new) and the related suites 40 passed.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found in COM-2526's pre-UAT on staging (1d425355a), 10 Dec ~23:45.** AST-64 in E2E Test Company has **Windows 11 Pro 26H2** on its Software tab, marked as its operating system and kept from its linked Entra ID device, with Mainstream support. Its Specification still reads Operating system **Not known**. The same happens for any hand-entered server whose OS is recorded only as installed software, e.g. AST-35 "VM with Windows Server 2019". COM-2526's own rule is that what a person entered wins over every source and is marked "entered". The operating system recorded on the asset is that entry; Compass already uses it to work out the asset's support.

**Done when**
1. A technology asset with operating-system software on its Software tab shows it in the Specification's **Operating system** tile, with that software's support, marked **entered**. One kept from its linked Entra ID device is marked **from its Entra ID device**. It wins over the agent, a cloud, Active Directory, Entra ID discovery and a feed. A source that says something different shows on hover, as for the other rows.
2. With two operating systems installed, the tile shows the first by name and says "and 1 more".
3. An asset with no operating-system software keeps today's behaviour: the agent first, then the others, and Not known when nothing says.
4. The same holds in the portal, and in Polaris's technology asset read.
5. Tests: entered OS wins over the agent's; kept-from-Entra is labelled as such; no OS → falls through to sources; two OSes.

**Independent**: it reads only what's already stored, adding no migration and no API shape (the specification row already carries value, source and note). Sprint 139, fix-forward of COM-2526.