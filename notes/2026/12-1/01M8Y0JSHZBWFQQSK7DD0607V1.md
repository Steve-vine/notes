---
id: 01M8Y0JSHZBWFQQSK7DD0607V1
created: 2026-12-03T13:12:58.68753Z
updated: 2026-12-03T16:33:18.487311Z
type: task
title: 'Wherever vulnerabilities are listed by title, the CVE or reference sits beside it as on the register, and a package''s title keeps its full version: "The linux 6.8.0-149 package has a known flaw · CVE-2024-14040"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2406
sprint: s5b5ggc
comments:
- id: 01M8Y34CEFC09T41ACJ8EMK761
  author: Steve Vine
  at: 2026-12-03T13:57:32.239385Z
  text: |-
    Built: PR #2414, merged to main 3 Dec 13:56 (68c7b043e). No migration.

    What you'll see:
    - The technology asset's Security tab ▸ Vulnerabilities shows the CVE beside each title in small grey text: "The linux 6.8.0-149.159 package has a known flaw  CVE-2024-14040". With several CVEs it shows the first and "+2", and hovering lists every one. With no CVE it shows the source's reference (CHB-17, a pen-test reference).
    - The asset's Overview ▸ Needs attention rows show the same: "VUL-36 · TLS 1.0 is on  CVE-2011-3389 +1".
    - In the User Portal, My vulnerabilities and the Open vulnerabilities card on an owner's asset both show it.
    - A Security Feed item's "Raised from this item" list shows it.
    - Polaris, when listing vulnerabilities to choose between or naming matching issues, gives "title · CVE-… +2".
    - A package's title keeps the version as the server reports it, including the distribution's build: "The openssl 3.0.13-0ubuntu3.5 package has a known flaw". Only an epoch ("1:") is dropped. This applies to Version match, to vulnerabilities raised from the Security Feed, and to Google Security Command Center findings.
    - An open one raised under the shorter title takes the full title at its next run. A title a person edited stays. Titles still never contain the CVE.
    - ADR 0129 has a dated Amended block, and the example in the IA brief is updated.

    **For you to check:**
    - The kernel reads "6.8.0-149.159", not "6.8.0-149". That's the kernel package's version exactly as the server reports it (Ubuntu's upload number after the dot), following the "as the system reports it" rule. If you'd rather it showed the kernel's release name, that's a small follow-up.
    - My actions and the actions email still read "VUL-12 · title on system" without the CVE, so same-titled Version match items still look alike there. They weren't on the list. Want a follow-up?

    Checked, with nothing to change: the Vulnerabilities Overview names systems, not titles (its "oldest critical and high" figure isn't shown as titles); the Inventory ▸ Technology pill is a severity and a count; a risk's page lists no vulnerabilities.

    Tested: screen tests for the asset card (one CVE, "+2", the hover list, a check reference, none), the Needs attention rows, both portal lists and the Security Feed raised list. Backend tests cover the full-version title, an open one following, and an edited title staying. CI was green.

    To check: on staging after the deploy, a server's Version match vulnerabilities show the full version with a different CVE beside each (titles change only after the next Version match run), plus the Needs attention rows, the portal lists and a Security Feed item's raised list.
- id: 01M8YC1KMQM245HW20SN4V0A3G
  author: Steve Vine
  at: 2026-12-03T16:33:18.487071Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed**

    Steps:
    1. As E2E Admin A, opened:
       - srv-rig-ubuntu ▸ Security tab ▸ Vulnerabilities;
       - the asset Overview ▸ Needs attention;
       - a Security Feed item's "Raised from this item";
       - the register.
    2. Recorded VUL-134 by hand on E2E Asset Owner's system.
    3. As E2E Asset Owner in the Portal, opened My vulnerabilities and their asset's card.
    4. Listed the Version match titles on both test servers through Polaris.

    Seen:
    - **Security tab:** e.g. "VUL-35 The libxml2 2.9.14+dfsg-1.3ubuntu3 package has a known flaw  CVE-2025-49796". Configuration rows show CHB-17, CHB-18, CHB-31 and CHC-28 beside them.
    - **Needs attention:** "VUL-35 · The libxml2 2.9.14+dfsg-1.3ubuntu3 package has a known flaw  CVE-2025-49796".
    - **Feed item:** "VUL-1 … Microsoft SQL Server Remote Code Execution Vulnerability  CVE-2026-54118".
    - **Portal:** both My vulnerabilities and the asset card show "… CVE-2023-48795".
    - **Titles:** full versions with no CVE: "The glibc 2.39-0ubuntu8.9 …", "The icu 74.2-1ubuntu3.1 …", "The cyrus-sasl2 2.1.28+dfsg1-5ubuntu3.1 …", and on Rocky "The curl-minimal, libcurl-minimal 7.76.1-43.el9 …".
    - **History:** VUL-37 shows the old title replaced at the first run after the deploy: "Title follows its source: was 'The libxml2 2.9.14+dfsg package has a known flaw'".
    - No row with several CVEs was on an asset card here, so "+N" wasn't seen on screen; the screen tests cover it.

    Files: ~/compass-uat/sprint-136/COM-2406/ (asset-security-tab-ubuntu.png, asset-overview-needs-attention.png, security-feed-raised-from-this-item.png, portal-my-vulnerabilities.png, portal-owner-asset-card.png, version-match-titles.txt).
assignee: steve
label:
- bug
priority: medium
task_status: review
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