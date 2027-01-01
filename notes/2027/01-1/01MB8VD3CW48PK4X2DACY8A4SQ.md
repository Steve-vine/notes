---
id: 01MB8VD3CW48PK4X2DACY8A4SQ
created: 2027-01-01T14:45:31.676616Z
updated: 2027-01-01T20:04:37.860384Z
type: task
title: 'Vulnerabilities: the title, description and "how to fix it" come from a source that still sees it, not one that says it''s fixed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2828
sprint: svc4rgm
comments:
- id: 01MB9CK6MP4GHH94Y0XV5WWQKD
  author: Steve Vine
  at: 2027-01-01T19:45:57.39859Z
  text: |-
    Merged to main (#2800). Not on staging yet.

    Where one source stops seeing a vulnerability and another still does, its title, description, how to fix it and CVSS come from the one that still does. Advice only the departed source gave is taken off. "Fix pending since" is the day those still seeing it first did. Anything a person edited is left alone. The hourly and nightly catch-ups correct existing entries.

    After the release, check VUL-11166 and VUL-13683.
- id: 01MB9DNCV4FPPKSK3FNZGRSZZ4
  author: Steve Vine
  at: 2027-01-01T20:04:37.860221Z
  text: 'Pre-UAT on staging (1 Jan): Couldn''t check: needs two real sources where one has stopped. Covered by tests. I''ll check VUL-11166 and VUL-13683 after production is upgraded.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found in the Vulnerabilities review, 1 Jan 2027 (production, v0.73.0).** Independent (no migration or API change expected).

## What's wrong
When two sources see the same vulnerability and the first one stops, the page keeps the first one's words, so it can tell people to install something already installed.
- VUL-11166 and VUL-13683 (bstr-production): titled "The linux-tools-common 6.8.0-155.155 package has a known flaw", how to fix "Update linux-tools-common to 6.8.0-163.163". Version match stopped seeing both at 12:31 on 1 Jan. Only AWS still does, for a different package (linux-image-aws 7.0.0) with no fix yet. So the page reads "Fix pending" and "Update linux-tools-common…" together. Most of the 65 in Waiting for a fix carry this title.
- VUL-37186 (mpazdocshare): the description and fix name the old build 20348.6016 and KB5143584, already installed. (Why it is open at all is COM-2813.)
- The same entries read "Fix pending since 2027-01-01", though AWS has seen them since 14 Dec.

## Cause
- `core/vulnerabilities/sources.py` `_what_sources_say`: findings are ordered by which source was sighted first. Whether a finding is gone comes only after the source, so it never lets another source lead.
- `core/vulnerabilities/fix_clock.py` `refresh`: when a fix stops being reported, the waiting date is set to today, not to when the remaining source first saw it.

## Fix
1. Findings still seen come before those that are gone, whichever source raised it first. Among those still seen, the order stays as today. With none still seen, the words stay as they are.
2. The same goes for CVSS, which uses the same order.
3. "Fix pending since" is the date the sources still seeing it first saw it. Settle whether a genuinely withdrawn fix should keep today's date.
4. A field a person edited is never replaced, as now.

## Done when
- A test has two sources, the first gone: title, description, fix and CVSS are the second's. When the first sees it again, its words return.
- The nightly catch-up corrects existing entries with no manual step.
- After release, VUL-11166 and VUL-13683 name linux-image-aws and don't say to update linux-tools-common.