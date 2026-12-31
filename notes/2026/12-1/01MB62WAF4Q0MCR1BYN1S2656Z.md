---
id: 01MB62WAF4Q0MCR1BYN1S2656Z
created: 2026-12-31T12:58:27.172662Z
updated: 2026-12-31T13:00:14.982172Z
type: task
title: A SAP timeline test fails on the last day of a quarter, blocking every pull request
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2787
sprint: svc4rgm
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found 31 Dec 2026 while working through sprint 147.

`SapViews.test.tsx` "puts a series on one row and opens each bar" adds a second entry dated tomorrow. The timeline opens on the current quarter, so on a quarter's last day tomorrow is off it and the test fails. The screen is right; only the test is wrong. Every pull request is red today because of it.

## Fix
Date the second entry next to today, inside today's quarter.

## Done when
- The test passes on any day, including the first and last of a quarter.