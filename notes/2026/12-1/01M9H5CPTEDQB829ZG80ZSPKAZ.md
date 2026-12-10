---
id: 01M9H5CPTEDQB829ZG80ZSPKAZ
created: 2026-12-10T23:42:36.366606Z
updated: 2026-12-10T23:42:39.465125Z
type: task
title: 'Specification: the operating system recorded on the asset fills its Operating system tile'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2529
sprint: sb9n123
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Found in COM-2526's pre-UAT on staging (1d425355a), 10 Dec ~23:45.** AST-64 in E2E Test Company has **Windows 11 Pro 26H2** on its Software tab, marked as its operating system and kept from its linked Entra ID device, with Mainstream support. Its Specification still reads Operating system **Not known**. The same happens for any hand-entered server whose OS is recorded only as installed software, e.g. AST-35 "VM with Windows Server 2019". COM-2526's own rule is that what a person entered wins over every source and is marked "entered". The operating system recorded on the asset is that entry; Compass already uses it to work out the asset's support.

**Done when**
1. A technology asset with operating-system software on its Software tab shows it in the Specification's **Operating system** tile, with that software's support, marked **entered**. One kept from its linked Entra ID device is marked **from its Entra ID device**. It wins over the agent, a cloud, Active Directory, Entra ID discovery and a feed. A source that says something different shows on hover, as for the other rows.
2. With two operating systems installed, the tile shows the first by name and says "and 1 more".
3. An asset with no operating-system software keeps today's behaviour: the agent first, then the others, and Not known when nothing says.
4. The same holds in the portal, and in Polaris's technology asset read.
5. Tests: entered OS wins over the agent's; kept-from-Entra is labelled as such; no OS → falls through to sources; two OSes.

**Independent**: it reads only what's already stored, adding no migration and no API shape (the specification row already carries value, source and note). Sprint 139, fix-forward of COM-2526.