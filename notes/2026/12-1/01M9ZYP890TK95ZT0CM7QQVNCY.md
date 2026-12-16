---
id: 01M9ZYP890TK95ZT0CM7QQVNCY
created: 2026-12-16T17:34:07.984628Z
updated: 2026-12-16T21:26:25.262457Z
type: task
title: Asset edit windows (Technology, Data, Software) are wider, and each IP address stays on one line with its source and delete button
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2581
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
![CleanShot 2026-12-16 at 17.33.47.png](attachments/2026/12/01M9ZYP890TK95ZT0CM7QQVNCY/CleanShot-2026-12-16-at-17.33.47.png)

Raised by Steve testing v0.50.0 on production, 16 Dec 2026.

## What's wrong
**Edit AST-183** (Twingate Connectors) is too narrow for an asset made of several machines. In **IP addresses**, each AWS address's source line ("From AWS: tgc-mgntproductionukpri-instance-network-mgntproductionukpri.zone-zonea, last seen Dec 16, 2026") doesn't fit beside the address. So each address takes **three lines**: the address and its Public / Internal switch, then the source on a line of its own, then the delete button alone underneath. The two Azure addresses, with short names, fit on one line, so the list is ragged and very long. The window is the same width (Mantine `xl`, about 780 px) for all three asset types.

## What people see after the fix
- The **Technology, Data and Software asset** edit windows (Add and Edit) are **wider**: about 1,100 px on a wide screen, and never wider than the screen (full width on a laptop or phone, as now).
- Fields that sit side by side (Kind / Environment and the like) keep their rows, so the wider window doesn't stretch a single field across the whole width where that would read badly. Long text fields (Description, Notes) use the width.
- **Each IP address is one row:** the address, Public / Internal, the source line, and the delete button at the right end, on the same line, as the Azure ones are now.
  - A source line too long for the space is shortened with "…", and the full text shows on hover.
  - The source line isn't pushed to a line of its own.
  - On a phone the row may wrap, but the delete button stays at the right of the address.
- Nothing else in the windows changes.

## Done when
- [ ] On production, Edit AST-183 shows all 9 IP addresses one per line, with the delete button on the same line, and the long AWS names shortened with the full name on hover.
- [ ] The Technology, Data and Software asset edit windows open wider on a wide screen and fit a laptop screen without a sideways scroll bar.
- [ ] Single-address assets look as tidy as before.
- [ ] `screen-conventions` and the Browser smoke pass (FieldRow alignment still holds).

## Notes
- Front end only, **independent**.
- Code: `inventory/ContainerModal.tsx`, `inventory/DataAssetModal.tsx`, `inventory/SoftwareAssetModal.tsx` (each `size="xl"`; use one shared width, e.g. `size={1100}` or a named size), `inventory/IpAddressesField.tsx` (row layout: no wrap, source text truncated with a tooltip, delete pinned right).
- If other windows should share the width, put it in one place, but don't change other windows in this task.
