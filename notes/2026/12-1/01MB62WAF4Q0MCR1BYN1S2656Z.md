---
id: 01MB62WAF4Q0MCR1BYN1S2656Z
created: 2026-12-31T12:58:27.172662Z
updated: 2026-12-31T13:16:21.615615Z
type: task
title: A SAP timeline test fails on the last day of a quarter, blocking every pull request
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2787
sprint: svc4rgm
comments:
- id: 01MB63X3P1K4AA0JARPJ2727F8
  author: Steve Vine
  at: 2026-12-31T13:16:21.569611Z
  text: Merged to main (#2758). The test now takes the day before when tomorrow is in the next quarter. Checked by running it today, 31 December, a quarter's last day. Nothing on screen changes, so there is nothing to test.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found 31 Dec 2026 while working through sprint 147.

`SapViews.test.tsx` "puts a series on one row and opens each bar" adds a second entry dated tomorrow. The timeline opens on the current quarter, so on a quarter's last day tomorrow is off it and the test fails. The screen is right; only the test is wrong. Every pull request is red today because of it.

## Fix
Date the second entry next to today, inside today's quarter.

## Done when
- The test passes on any day, including the first and last of a quarter.