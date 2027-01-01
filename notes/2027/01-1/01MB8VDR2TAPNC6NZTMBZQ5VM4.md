---
id: 01MB8VDR2TAPNC6NZTMBZQ5VM4
created: 2027-01-01T14:45:52.858322Z
updated: 2027-01-01T14:45:58.930341Z
type: task
title: 'Vulnerabilities ▸ latest reads: a cloud read that couldn''t see everything says so, instead of "done, 0 findings"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2831
sprint: svc4rgm
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Found in the Vulnerabilities review, 1 Jan 2027 (production, v0.73.0).** Independent (no migration expected).

## What's wrong
Two Azure reads, at 06:41 and 06:42 on 1 Jan, are listed as done with 0 findings and no error. The two smaller Azure accounts normally return 12 and 35 every time, and did so again at 12:46 and 12:51. Nothing was closed, so no figure is wrong, but the list reads as a healthy read that found nothing.

## Likely cause (confirm first)
`core/vulnerabilities/clouds/__init__.py` `record` keeps what stopped part of a read (`problems`) on the connection only. The read itself is saved as done with no error. The next good read then replaces the connection's note, so nothing remains to show what happened. What went wrong at 06:41 wasn't confirmed: check the logs for that time. If Azure really answered with an empty list and no error, that case needs handling too.

## Fix
1. Keep a read's problems with the read, and show them in the list of reads and through Polaris: "Partly read", with the reason.
2. An account that usually has findings and returns none without an error reads "Returned nothing, usually 35", and closes nothing.

## Done when
- A test has a read with a problem: it reads Partly read with its reason, and still does after the next good read.
- A test has an empty answer from an account with open findings: it is flagged and closes nothing.