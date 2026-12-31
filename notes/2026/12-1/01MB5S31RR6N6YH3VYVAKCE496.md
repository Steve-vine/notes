---
id: 01MB5S31RR6N6YH3VYVAKCE496
created: 2026-12-31T10:07:21.880192Z
updated: 2026-12-31T10:07:21.880192Z
type: task
title: Emails don't wait behind long feeds
priority: high
label: improvement
assignee: steve
task_status: todo
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2780
---
## Why

Emails share the general queue with feeds and directory reads, and that queue runs two jobs at a time. When two long ones run together, every email waits for them.

Seen on staging, 31 Dec: two feeds that take about 20 minutes each restarted at 09:54 after a deploy. A vendor's questionnaire invitation queued at 09:54:04 was still waiting at 10:06, and the browser check failed because of it. The same can happen on production with sign-in codes, invitations and notices.

## What changes for people

An email Compass sends for something a person just did leaves within seconds, whatever else is running.

## Suggested approach

Give emails their own queue, as Test and Refresh buttons, access changes and the nightly figures already have. It needs one more worker container, at about 340 MB.