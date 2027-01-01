---
id: 01MB8CJRT9M3KR3X1V25QBXSYZ
created: 2027-01-01T10:26:28.809166Z
updated: 2027-01-01T20:04:06.80074Z
type: task
title: 'Inventory ▸ Devices: an "Open vulnerabilities" column, and Missing patches as a pill for each severity, as on Technology assets; a device''s window leaves missing patches out of its vulnerabilities'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2800
sprint: svc4rgm
comments:
- id: 01MB92JZ7CTZGB21HAR3CQ4TFM
  author: Steve Vine
  at: 2027-01-01T16:51:04.044213Z
  text: |-
    Built and merged (PR #2789). Independent.

    Inventory ▸ Devices: Open vulnerabilities and Missing patches now show a pill for each severity, as Technology assets do, each opening what it counts.

    - A patch reported on a device is recognised as a patch there too, so nothing is counted in both columns.
    - A device joined to a technology asset says "On AST-n" and its vulnerabilities are counted there.
    - Polaris gives the same figures.

    Checked: 12 backend and 159 screen tests pass.

    Before a release I'll count on production the patch entries in Vulnerabilities on devices that aren't in the device's own patch list, as those would leave both counts.
- id: 01MB9DMEGGMR6ZDQQTSTGWK426
  author: Steve Vine
  at: 2027-01-01T20:04:06.800545Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed for the columns, and a device''s window counts its missing patches on their own line (E2E-LT-20: 8). To look at on production: staging has few devices with real vulnerabilities, so check one laptop''s Open vulnerabilities against its window.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "Devices doesn't have the open vulnerabilities column, could it have one easily?" Told what it would hold today, and offered the three parts below as one task: "Yes, log that as one task in sprint 147".

## Today
- Devices has no vulnerabilities column. Missing patches is a plain number.
- Vulnerabilities are already held per device (`fleet_device_id`), and a device's window lists them, missing patches included.
- On production, 881 are open on devices: about 620 are missing patches from Automox, about 260 are failed Endpoint baseline checks. None are software vulnerabilities, as nothing reports or infers those for devices yet. Steve knows the column will show little until something does.

## Fix
1. **Open vulnerabilities column:** a pill for each severity with something open, worst first, drawn by COM-2799's shared piece. Same rules as Technology assets (COM-2790): open only, no missing patches, no Possible ones. It opens the Register on that device with "Leave out missing patches" on. Sorts worst first; only for someone who can see vulnerabilities; can be hidden.
2. **Missing patches column:** the same pills, including Not rated, in place of the number. It counts the same patches as now, so the total still agrees with the Overview. The hover says how many are overdue. What it opens, and the cell when the count isn't known, stay as they are.
3. **A device's window ▸ Vulnerabilities:** leaves out missing patches, in its list, its count, its overdue badge and "Open in Vulnerabilities", so all match the column. The patches stay in the window's own patch list.
4. Polaris's device list gives both by severity.

## Check while building
- A patch in the vulnerabilities but not in the device's patch list would vanish from both. Count any on production first; if there are some, tell Steve before hiding them.
- A device joined to a technology asset has its vulnerabilities on the asset. Decide what its row shows so nothing is counted twice.
- The list reads every device at once (about 1,800 on production): read the counts in one query, and keep the list as quick as it is now.

## Done when
- Each number equals the list it opens, and a device's window agrees with its row.
- Missing patches across the list equals the Overview's devices figure.
- Pills look the same on Devices, Technology assets and Code and images, on one line.
- A missing patch is never counted as a vulnerability on a device.

After COM-2799. On the chain: an API change, no migration. Not started: waiting for Steve.