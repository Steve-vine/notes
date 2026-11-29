---
id: 01M8K6PWF8YP62M5Y3QCC9HG5J
created: 2026-11-29T08:28:25.448478Z
updated: 2026-11-29T21:15:27.23776Z
type: task
title: 'Cloud Linux servers are judged exactly, like agent servers: each package against its own distribution''s fix, from what AWS and Azure report'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2250
sprint: srsrrbg
comments:
- id: 01M8M6Z4FC3ESP06XW3XPM442S
  author: Steve Vine
  at: 2026-11-29T17:52:10.219767Z
  text: |-
    Built: PR #2289, merged to main (goes to staging with the sprint's deploy).

    What people now see
    - A Linux server whose cloud lists its packages (AWS Systems Manager Inventory, Azure Change Tracking) is judged exactly like one reporting through the agent: its missing security fixes and "No fix available yet" on its Patch level card (judged by fixes, 14/7 days), Version match vulnerabilities raised and closed, "Affects us: exact match" on the feed item naming the server and its package version, and Polaris's "who is exposed" and "what's missing". A company needs no server agent for any of this.
    - Ubuntu and Debian: the cloud lists packages by their own name (libssl3) where the advisory names the package they're built from (openssl). Each advisory's own list of the packages it ships, with their fixed versions, now matches them. Advisories Compass had already read are read once more to pick this up, a run's worth at a time, so cloud servers fill in over the first few hours after the deploy.
    - Rocky, Red Hat and Alma: where the cloud gives a package's epoch (Systems Manager does), it is compared first, as for agent servers.
    - A cloud server whose list doesn't say which release it runs reads "Can't tell exactly: the cloud's software list doesn't say which release it runs" on its Patch level card, and keeps the possible route.
    - A server reporting through both the agent and its cloud is judged once, from the agent; the cloud's list never replaces the agent's answers.

    What I found about the clouds (the task's open question)
    - Systems Manager gives each package's name, full version, release, epoch and architecture: enough.
    - Change Tracking gives each package's name and version only, no epoch. Rather than read such a package as older than every fix that carries an epoch (which would raise false vulnerabilities), Compass compares it without the fix's epoch. A distribution doesn't change a package's epoch within a release, so this is safe in practice. Change Tracking servers are judged, not "can't tell".
    - On staging, the AWS servers' lists look exactly as expected (Ubuntu 24.04 with full package versions). The Amazon Linux 2023 servers stay as they are: Amazon Linux isn't one of the five distributions Compass judges.

    Differences from the task
    - "Doesn't give a package's full version" can't be detected reliably (a short version is valid for some packages), so it isn't a separate message; only an unknown release is.
    - Google Cloud (VM Manager) isn't covered: the task named AWS and Azure.

    What Steve should look at
    - After the deploy and a discovery read of the E2E company's AWS account, an Ubuntu 24.04 server's asset (e.g. bstr-staging) should show a Patch level card judged by fixes, with any missing ones listed by package. It may take a couple of hours for the Linux distributions source to re-read its advisories. No Azure Linux machine is on staging, so Change Tracking is proven in CI only.
- id: 01M8MJK4HDYJ3CQ7FZ190B868T
  author: Steve Vine
  at: 2026-11-29T21:15:19.981011Z
  text: |-
    **Couldn't check** (pre-UAT, 29 Nov)

    What I looked for: any Linux server in E2E Test Company found through AWS or Azure.
    - E2E Test Company has no cloud connection (by design: the test company must never have one). Its Discovered tab has only the three agent servers in Inventory and two CRM accounts awaiting a decision, and none of its technology assets came from a cloud. So there's no cloud Linux server there to judge.
    - The Ubuntu 24.04 server named in the Built comment (bstr-staging) isn't in E2E Test Company, so it's outside what the pre-UAT pass may open.

    What Steve should look at: bstr-staging's Patch level card in the company whose AWS account finds it, after a discovery read. It should be judged by fixes (missing ones listed by package), or say "Can't tell exactly: the cloud's software list doesn't say which release it runs". The Built comment says the advisories may take a couple of hours to be read again. (The AWS tile on Admin ▸ Integrations ▸ Core read "Needs attention: the last read of 1 account didn't finish" this evening, which may delay it.)

    No screenshots.
assignee: steve
label:
- feature
priority: high
task_status: review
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