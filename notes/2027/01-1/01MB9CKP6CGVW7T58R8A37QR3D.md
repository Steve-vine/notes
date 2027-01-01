---
id: 01MB9CKP6CGVW7T58R8A37QR3D
created: 2027-01-01T19:46:13.32444Z
updated: 2027-01-01T19:46:13.32444Z
type: task
title: 'Technology asset ▸ Software: software left under no entry shows as Not in Software register'
assignee: steve
label: bug
task_status: backlog
priority: low
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2838
---
Found while checking COM-2818 on a copy of production, 1 Jan 2027.

Since COM-2818 an entry no longer lists software that is another product's. Where that product has no Software entry, the software shows nowhere on the asset's Software tab: the earlier filing still marks it as in the register, so it isn't under Not in Software register either.

On production: 114 installs of 40 titles. Mostly Visual Studio and SQL Server parts and updaters, and ASP.NET Core Shared Framework on 9 servers. Products still lists them and advisories still cover them.

## Done when
- Software on an asset that no entry lists shows under Not in Software register, unless it was discarded or its product is Not tracked, and the asset's support reads it.