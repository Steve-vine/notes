---
id: 01MA2NT29ZRH9X8RFQ4KZEPV1R
created: 2026-12-17T18:56:36.671177Z
updated: 2026-12-17T19:10:32.253762Z
type: task
title: Access Control's lists pan sideways on a phone when a name is one long word
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2606
sprint: s7jttha
assignee: steve
label:
- bug
priority: low
task_status: active
---
Found in Claude's pre-UAT pass of COM-2596 on staging, 17 Dec 2026.

## What's wrong
On a phone, Access Control ▸ Coverage is 15px wider than the screen. A group called `Twingate.Application.Chinwag.AI.Voice.Agent.Portal.UK` has no spaces, so it can't wrap. Any of the tab's lists does the same with a name like that.

## Done when
- [ ] On a phone, a long name breaks onto a new line and no Access Control list pans sideways: Role matrix, Requests, Validation, Recertification, Coverage, Reports, Conditional Access.
- [ ] Nothing changes on a desktop.