---
id: 01MA2NT29ZRH9X8RFQ4KZEPV1R
created: 2026-12-17T18:56:36.671177Z
updated: 2026-12-17T18:56:36.671177Z
type: task
title: Access Control ▸ Coverage pans sideways on a phone
task_status: active
assignee: steve
priority: low
label: bug
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2606
---
Found in Claude's pre-UAT pass of COM-2596 on staging, 17 Dec 2026.

## What's wrong
With real figures, the coverage card at the top of the tab is 15px wider than a phone: the trend line never moves below the figure.

## Done when
- [ ] On a phone the trend sits under the figure and nothing pans sideways.
- [ ] On a desktop the card looks as it does today.