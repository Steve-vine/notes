---
id: 01M8K98RNYD582SSGBRA4NY4XN
created: 2026-11-29T09:13:08.542243Z
updated: 2026-11-29T14:41:20.303154Z
type: task
title: The browser used for pre-UAT can watch a script run without losing its connection
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2259
sprint: stm49ky
comments:
- id: 01M8KQG68S7ZPBM85C3NSPEG0B
  author: Steve Vine
  at: 2026-11-29T13:21:51.897008Z
  text: |-
    Built and merged: PR #2270 (main 497b185df). Test tooling only.

    What changes: the browser Claude drives for pre-UAT now runs in a container on g5 with a network of its own (the official Playwright MCP image at the same version as before, mcr.microsoft.com/playwright/mcp:v0.0.83), started by scripts/e2e/browser-mcp.sh. A new Pod on the host adds a network interface that never reaches the container, so Chromium no longer drops in-flight requests (ERR_NETWORK_CHANGED). Everything else is the same: headless Chromium, in-memory profile, only the three staging sites, passwords typed by name, screenshots under ~/compass-uat/browser. The staging names point at g5's ingress inside it, as /etc/hosts does on the host. .mcp.json starts it from the repo root (any worktree); scripts/e2e/README.md says how.

    Checked on g5: the server starts, staging's login page loads, another site is blocked; and 25 of 25 page loads passed while three loops kept starting containers on the host (each adds a network interface, as a Pod does).

    Still to see: the Done-when itself (Try it on a Python script answering on screen, a run page moving Running → Succeeded on its own) in this sprint's pre-UAT, from a session started after this change (a running session keeps its old browser).
- id: 01M8KW1PXFEG5T5ZMKSXB7Q47K
  author: Steve Vine
  at: 2026-11-29T14:41:20.302948Z
  text: 'Pre-UAT (staging e7116a0b9): **Passed.** In the containerised browser (same image, network and staging-name mapping as the new MCP), signed in as E2E Admin B: Try it on "Restart a service on the Linux test server (UAT 134)" showed its answer on screen ("Would send to … this command, exactly"); Run now opened the run''s own panel at Queued and it moved to Succeeded by itself (took 3.7 s), while the generator''s sealed Pod started on g5. No request failed; no ERR_NETWORK_CHANGED. Screenshots: ~/compass-uat/134/COM-2259/ and COM-2268/.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (test tooling only).

## What's wrong
The headless browser Claude drives for pre-UAT (ADR 0135) runs on g5 itself, the machine the cluster runs on. Every time a script pod starts, a new network interface appears on g5, Chromium treats it as the network changing, and any request in flight fails (ERR_NETWORK_CHANGED). In sprint 132's pre-UAT, Try it and a running run's page couldn't be watched in the browser and had to be checked through the API instead. The same would happen to any feature that starts pods while someone waits.

## What changes
- The browser runs somewhere a new pod doesn't disturb: in a container with its own network, or on another machine. It keeps the same staging-only allowlist and the same way of typing passwords by name.
- `scripts/e2e/README.md` says how.

**Done when:** in the pre-UAT browser, Try it on a Python script shows its answer on screen, and an open run's page updates from Running to Succeeded on its own.