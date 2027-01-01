---
id: 01MB8JH8HRF9SXYMAR3YMS7XMF
created: 2027-01-01T12:10:30.840564Z
updated: 2027-01-01T20:04:36.758453Z
type: task
title: 'Clusters: the IP addresses of machines that no longer exist come off the asset'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2825
sprint: svc4rgm
comments:
- id: 01MB9CK6J2MJWDDNX03Q7Q54M2
  author: Steve Vine
  at: 2027-01-01T19:45:57.314752Z
  text: |-
    Merged to main (#2798). Not on staging yet.

    When a cluster's short-lived machine goes, the IP addresses it gave the asset go with it, unless something still running on the same asset reports them too. An address a person entered stays. Addresses left behind before this come off on the next read.

    After the release, look at AST-179, AST-180 and AST-181 once their accounts have been read.
- id: 01MB9DNBRP36QRQ03STQK8FPM1
  author: Steve Vine
  at: 2027-01-01T20:04:36.758272Z
  text: 'Pre-UAT on staging (1 Jan): Couldn''t check: needs a real cluster. Covered by tests. I''ll check AST-179, AST-180 and AST-181 after production is upgraded and has read AWS.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent.

## What's wrong
The review found AST-179 listing 23 IP addresses for 12 live machines; the other 11 belong to machines gone since 29 or 31 Dec. By count, AST-180 has 5 too many and AST-181 has 1. The list grows with every machine replaced. AWS reuses addresses, so a finding matched by IP address could land on the wrong asset (none seen).

## Cause
`core/discovery/sync.py` deletes an auto-scaled machine outright (COM-2683). `core/discovery/addresses.py` takes off only the addresses of resources still on record as gone, so a deleted one's are never removed.

## Fix
1. When a transient machine is deleted, take off the addresses discovery added from it, unless a live machine beneath the same asset reports the same one. A person's own entry stays.
2. Clear the ones already left behind, on the next read or once in a migration.

## Done when
- AST-179, AST-180 and AST-181 list only their live machines' addresses.
- A test replaces a node and checks both addresses.