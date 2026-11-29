---
id: 01M8K6PWF8YP62M5Y3QCC9HG5J
created: 2026-11-29T08:28:25.448478Z
updated: 2026-11-29T17:13:49.53667Z
type: task
title: 'Cloud Linux servers are judged exactly, like agent servers: each package against its own distribution''s fix, from what AWS and Azure report'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2250
sprint: srsrrbg
assignee: steve
label:
- feature
priority: high
task_status: active
---
**On the chain** (expected: package details kept from cloud reads). Follows ADR 0188 §4. Deferred from COM-2215.

## Why
A Linux server in AWS or Azure is only "possibly affected". Exact matching needs two things for each package:
- which distribution release the server runs;
- what each package is called in that distribution's advisories.

The cloud reads didn't keep either, so only servers reporting through the agent are judged exactly today.

## What people see
- **Same treatment as agent servers:** a Linux server discovered through AWS Systems Manager or Azure Change Tracking gets the same exact treatment as one reporting through the agent:
  - its missing security fixes and "No fix available yet" list on its Patch level card (judged by fixes, 14/7 days);
  - Version match vulnerabilities raised and closed;
  - "Affects us: exact match" on the feed item, naming the server and its package version;
  - Polaris's "who is exposed" and "what's missing".
- **Cloud doesn't say enough:** if the cloud doesn't give a package's full version, or doesn't say which release the server runs, that server reads "can't tell exactly: the cloud's software list doesn't say …". It keeps the possible route, as today.
- **Both sources:** a server reporting through the agent and the cloud is judged once, from the agent, which knows more.

## Notes (technical)
- **Release:**
  - AWS: from the instance's platform name and version in Systems Manager (Ubuntu 22.04, Rocky 9…).
  - Azure: from the VM's image reference or Change Tracking's OS fields.
  - Map to the OSV ecosystem as `linux.py` does for the agent.
- **Package names:**
  - Debian and Ubuntu advisories name source packages; cloud lists give binary names. Map binary to source from the advisory data itself (OSV records list each fix's binary packages) rather than a per-distribution table.
  - rpm distributions name binary packages already.
  - Keep epoch and release where the cloud gives them (SSM's Application inventory has both for rpm).
- **No per-service logic in matching:** each cloud reader fills the same fields the agent's packages do (ADR 0147 §9's spirit).
- **Open question:** check what Azure Change Tracking's software inventory actually gives for Linux packages before building.

**Done when:** in CI, a cloud Ubuntu server with an older binary package of a fixed source package is missing the fix, and a cloud Rocky server compares epoch first; a cloud server whose release is unknown reads "can't tell". On staging, any Linux server the E2E company's cloud discovery reports is judged exactly (or says why not).