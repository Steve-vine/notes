---
id: 01MB8VDR2TAPNC6NZTMBZQ5VM4
created: 2027-01-01T14:45:52.858322Z
updated: 2027-01-01T20:04:38.90896Z
type: task
title: 'Vulnerabilities ▸ latest reads: a cloud read that couldn''t see everything says so, instead of "done, 0 findings"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2831
sprint: svc4rgm
comments:
- id: 01MB9CK6S0VDNRVM16EXN57A4B
  author: Steve Vine
  at: 2027-01-01T19:45:57.535937Z
  text: |-
    Merged to main (#2804). Not on staging yet.

    Cause, from production's logs: at 06:41 and 06:42 on 1 January, Azure answered the Defender recommendations read with a server error. Compass noted it only on the connection, and the next good read replaced the note.

    - A read now keeps what stopped it. Polaris's list of latest reads says Partly read, with the reason. That list is only in Polaris: no screen shows cloud reads one by one.
    - An account that usually has findings and returns nothing, without an error, reads "Returned nothing, usually 35" and closes nothing. My choice: if it says the same three reads running, it is believed, so an account that really is clear doesn't stay open for ever.

    Reads from before the release can't be marked.
- id: 01MB9DNDVW9AFK5KJM74111EZ9
  author: Steve Vine
  at: 2027-01-01T20:04:38.908745Z
  text: 'Pre-UAT on staging (1 Jan): Couldn''t check: needs a real cloud account answering in part. Covered by tests. It shows through Polaris''s latest reads, next time one happens.'
assignee: steve
label:
- bug
priority: medium
task_status: review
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