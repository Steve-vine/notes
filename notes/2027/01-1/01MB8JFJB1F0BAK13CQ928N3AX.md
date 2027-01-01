---
id: 01MB8JFJB1F0BAK13CQ928N3AX
created: 2027-01-01T12:09:35.329474Z
updated: 2027-01-01T20:04:18.340539Z
type: task
title: 'Patching tab names the wrong Windows update: a server''s patch must be named by the newest build it needs, so installing it closes everything listed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2815
sprint: svc4rgm
comments:
- id: 01MB8QWZFBEQ52BJN6S8KXRBMB
  author: Steve Vine
  at: 2027-01-01T13:44:17.642991Z
  text: |-
    Merged in #2775.

    What changed
    - A missing patch is named by the newest build or version it needs, not by whichever vulnerability came first.
    - Newest is judged by each platform's own version rules, so Linux packages order correctly too.
    - The same name shows on the Missing patches window and the asset's Patching tab. Entries a source reports for the same patch still count once.

    Tested: the patch and server patching tests, and the Inventory figures.
- id: 01MB9DMSS40TDKGMDQXETFFECY
  author: Steve Vine
  at: 2027-01-01T20:04:18.340331Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. AST-71''s Patching tab shows one Windows patch, KB5143582, closing 654 vulnerabilities.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent.

## What's wrong
A server's missing Windows patch is one patch (ADR 0204), but its name can be an older update than the one it needs. Installing the update named leaves a critical, known-exploited vulnerability (CVE-2026-105519) open.

Checked on production: the patch named, against the update that CVE needs.
- AST-177 MPWXEXCHANGE: KB5134633, needs KB5143588
- MPWXHVHOST4: KB5134640, needs KB5143582
- MPWXHVHOST6: KB5133464, needs KB5143584
- MPWXSQLVM2: KB5134640, needs KB5143582

The review also reported MPWXSQLCLU01 (AST-66), MPWXSQLVM1 (AST-124), MPWXHVHOST3 (AST-3) and MPWXDATAWH (AST-14).

## Cause
`core/asset_patches.py` `_own_names` picks the row with the latest `released` timestamp. Its own docstring says "named by the newest release it would bring". One CVE stamped 10 Dec 08:00 beats another stamped 10 Dec 00:00 that needs a higher build.

## Fix
1. Name the patch by the highest fixed build (Windows, SQL Server, Exchange) or package version (Linux), not by release time. Compare versions, never text.
2. The same name everywhere a server's patch is named.

## Done when
- The four servers above name the update that closes every vulnerability counted in the patch.
- A test has two fixes released the same day, the lower build stamped later.