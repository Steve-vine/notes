---
id: 01MB6BGS3Z1K3EM5QPF34MKV71
created: 2026-12-31T15:29:26.143953Z
updated: 2026-12-31T15:53:48.816991Z
type: task
title: A Linux server (SSH) test fails at random, blocking pull requests
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2792
sprint: svc4rgm
comments:
- id: 01MB6CX9HHSMKK1VXTR64ZA2GZ
  author: Steve Vine
  at: 2026-12-31T15:53:44.753202Z
  text: 'Merged to main (#2766), tests only. 420 commands from six clients at once: 3 failed before the change, none after. Nothing on screen changes, so there is nothing to test.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found 31 Dec 2026: it failed PR #2763 once, one test of 7,181, and passed in every other run that day.

The tests' own SSH server (`tests/ssh_support.py`) answers a command from a second thread. When the answer is instant, that thread can close the channel before the server has acknowledged the command, and the client sees "Channel closed". A real server acknowledges first. Compass itself is right; only the tests change.

## Fix
The test server waits until its acknowledgement has gone before it answers.

## Done when
- The SSH tests pass 200 times in a row on a busy machine.