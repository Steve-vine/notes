---
id: 01M8K98RNYD582SSGBRA4NY4XN
created: 2026-11-29T09:13:08.542243Z
updated: 2026-11-29T13:00:44.034902Z
type: task
title: The browser used for pre-UAT can watch a script run without losing its connection
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2259
sprint: stm49ky
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (test tooling only).

## What's wrong
The headless browser Claude drives for pre-UAT (ADR 0135) runs on g5 itself, the machine the cluster runs on. Every time a script pod starts, a new network interface appears on g5, Chromium treats it as the network changing, and any request in flight fails (ERR_NETWORK_CHANGED). In sprint 132's pre-UAT, Try it and a running run's page couldn't be watched in the browser and had to be checked through the API instead. The same would happen to any feature that starts pods while someone waits.

## What changes
- The browser runs somewhere a new pod doesn't disturb: in a container with its own network, or on another machine. It keeps the same staging-only allowlist and the same way of typing passwords by name.
- `scripts/e2e/README.md` says how.

**Done when:** in the pre-UAT browser, Try it on a Python script shows its answer on screen, and an open run's page updates from Running to Succeeded on its own.