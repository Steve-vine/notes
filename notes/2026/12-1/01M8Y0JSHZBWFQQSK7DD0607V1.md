---
id: 01M8Y0JSHZBWFQQSK7DD0607V1
created: 2026-12-03T13:12:58.68753Z
updated: 2026-12-03T13:13:10.098299Z
type: task
title: 'Wherever vulnerabilities are listed by title, the CVE or reference sits beside it as on the register, and a package''s title keeps its full version: "The linux 6.8.0-149 package has a known flaw · CVE-2024-14040"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2406
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (screens and titles). Found 3 Dec on production with datadogmonitor (AST-176).

## What happens now
- Version match raised 14 vulnerabilities on datadogmonitor, each for a different CVE. On the technology asset's **Security tab ▸ Vulnerabilities** card, all 14 read exactly **"The linux 6.8.0 package has a known flaw"**: severity, VUL number and title, with no CVE. They look like duplicates.
- Titles are the same on purpose (COM-2386): a title names the problem, never the CVE, so one problem groups across servers. The **register list** shows each one's references beside the title in quieter text (COM-2385). The asset's card (and other short lists) don't.
- The title drops the package's build: "linux 6.8.0", not "6.8.0-149", so you can't tell which kernel it's about.

## What Steve wants
- **Every list that shows vulnerabilities by title shows the CVE or reference beside it**, quieter, as the register does. With several CVEs, the first plus "+2". With none, the source's reference (CHB-17, a pen-test reference). Check every one:
  - the technology asset's Security tab;
  - the Vulnerabilities Overview (oldest critical and high, systems carrying most);
  - a person's vulnerabilities in the User Portal;
  - the Security Feed item's "raised" list;
  - risk links;
  - the vulnerabilities column and pill on Inventory (COM-2370);
  - Polaris's short lists where it gives titles alone.
- **A package's title keeps the version as the system reports it**, including the distribution's build: "The linux 6.8.0-149 package has a known flaw", "The openssl 3.0.13-0ubuntu3.5 package has a known flaw". An open vulnerability raised under the shorter title takes the full one at its next run, unless a person changed its title.
- The title still never carries the CVE, the server or the advisory's words (COM-2386 stands).

## Done when
- On production, datadogmonitor's Security tab lists its Version match vulnerabilities as "The linux 6.8.0-149 package has a known flaw · CVE-2024-14040" and so on, each distinct at a glance. (If COM-2405 has closed them by then, check with any server's Version match vulnerabilities.)
- The other lists above show the reference beside the title.
- A test covers the reference beside the title on the asset card, "+N" for several CVEs, and a package title keeping its build.