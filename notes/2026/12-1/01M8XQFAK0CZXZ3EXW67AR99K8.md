---
id: 01M8XQFAK0CZXZ3EXW67AR99K8
created: 2026-12-03T10:33:47.872413Z
updated: 2026-12-03T16:32:50.981913Z
type: task
title: 'An Ubuntu or Debian server''s own packages stay out of Discovered ▸ Software: only software someone added (datadog-agent, amagent…) is suggested, not hundreds of fonts, libraries and tools Ubuntu supplies'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2397
sprint: s5b5ggc
comments:
- id: 01M8XVQJEDJT3AWT9JC0W966N2
  author: Steve Vine
  at: 2026-12-03T11:48:12.365351Z
  text: |-
    Built: PR #2408, merged to main 3 Dec 11:47 (721964462). No migration.

    What you'll see:
    - The agent now also reads who maintains each package on an Ubuntu or Debian server. A package Ubuntu or Debian maintains counts as part of the operating system, whichever repository it came from.
    - It's recognised by maintainer ("Ubuntu Developers", "Ubuntu Kernel Team", "Debian … Team") or by an address at ubuntu.com, canonical.com, debian.org or debian.net. That covers the many packages Ubuntu carries from Debian unchanged (fonts, Perl libraries, ed, bash-completion…). It's a general rule, never a list of names.
    - These are hidden from Discovered ▸ Software by default, like Windows' own programs and Rocky's system packages, and still visible with "include the operating system's packages".
    - Software someone added is still suggested: datadog-agent, amagent (Automox), Docker, osquery, and anything built outside the distribution (a PPA, the PostgreSQL project's repository, PHP from deb.sury.org). A version that says it was built elsewhere wins over a Debian maintainer.
    - Products Compass knows (SQL Server, PostgreSQL, MySQL, Python, Node.js, .NET, Java) are never hidden, even from Ubuntu's own repository.
    - At a server's next read, its waiting suggestions that turn out to be Ubuntu's or Debian's own leave Discovered ▸ Software by themselves, and its OS-package count rises. Nothing you already added, matched or discarded changes.
    - AWS Systems Manager package lists on Ubuntu that carry the maintainer are judged the same way.
    - ADR 0187 has a dated Amended block.

    **For you to decide:**
    - **nginx and OpenSSL:** the task says they're never hidden, but they aren't products Compass knows today (on Rocky either, where the rpm vendor decides). So nginx or OpenSSL from Ubuntu's own repository is hidden as part of the OS. Making them always visible means adding them to the known products, which changes their references and so earlier decisions on them. It would be a separate task. Want one?
    - **Old kernels:** datadogmonitor lists about 100 old linux-image-5.4/5.15 kernels on a 24.04 server. They're probably removed packages whose settings files remain. They're now hidden as Ubuntu Kernel Team packages, but they aren't really installed. Reading each package's status would drop them. Worth a small task?
    - **Known gap:** a Debian-carried package whose maintainer uses a personal address (e.g. emacsen-common) is still suggested. osquery gives no other origin for it.

    Until a server answers the new question, it's judged by Ubuntu's version marks only, as before; nothing breaks.

    Tested: unit tests for an Ubuntu package, Debian-carried packages, third-party debs, known products from Ubuntu's repository, and an old answer without maintainers. An integration test runs a read without maintainers, a person adding one package and discarding another, then a read with maintainers: the OS packages are hidden, datadog-agent, amagent and PostgreSQL stay, the count rises, and the person's decisions are unchanged. The new query was checked with osqueryi on staging's Ubuntu rig. CI was green.

    To check: on staging after the deploy, Read now on srv-rig-ubuntu leaves only third-party software (osquery) waiting. In production after release, datadogmonitor's next read shows datadog-agent and amagent and none of Ubuntu's fonts or libraries.
- id: 01M8YC0RS55TRHP3BCGPDYQ392
  author: Steve Vine
  at: 2026-12-03T16:32:50.981649Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed**

    Steps:
    1. Listed Discovered ▸ Software.
    2. Read now on srv-rig-ubuntu (the read landed at 16:05).
    3. Listed it again.

    Seen:
    - Waiting suggestions went from 60 to 46, and "OS packages left out" from 264 to 278.
    - The 14 Ubuntu packages are gone (libacl1, libdb5.3t64, libgpg-error0, libhogweed6t64, libidn2-0, liblz4-1, libmd0, libnettle8t64, libunistring5, libzstd1, publicsuffix, sensible-utils, ubuntu-keyring, unminimize).
    - From the Linux test servers only third-party osquery is left, plus Rocky's gpg-pubkey (unchanged).
    - The 5 already in Inventory are unchanged.

    Files: ~/compass-uat/sprint-136/COM-2397/ (software-suggestions-before-read.txt, software-suggestions-after-read.txt).
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (likely screen and matching only, no migration). Found 3 Dec on production with the first Linux server, datadogmonitor (AST-176, Ubuntu 24.04.5).

## What happens now
- The agent read its 2,397 packages. Compass set aside 1,781 as Ubuntu's own (hidden like Windows' own programs, COM-2311).
- **Several hundred more Ubuntu packages** landed in **Discovered ▸ Software** as Application suggestions waiting for a person: acl, adwaita-icon-theme, alsa-topology-conf, bash-completion, command-not-found, dictionaries-common, docbook-xml, ed, emacsen-common, dozens of fonts-*, and so on.
- The real finds, **datadog-agent 7** and **amagent** (Automox), are buried among them. Every further Ubuntu server will add more.
- Windows and the Red Hat family are told apart by publisher or vendor. Debian and Ubuntu packages carry no vendor in what the agent reads, so this server's leftovers aren't marked.

## What Steve wants
- A package **Ubuntu or Debian itself supplies** counts as part of the operating system, whichever repository it came from (main, universe, restricted, multiverse). It's hidden by default like the others, and still visible with "include the operating system's packages".
- Software that **someone added** is still suggested: a package from a third-party repository (Datadog's, Automox's, Docker's, Microsoft's…) or one installed by hand.
- **Decide on Compass's side what to read.** For example, the agent can read each package's maintainer or origin (osquery's deb_packages has `maintainer`; an Ubuntu package is maintained by "Ubuntu Developers" or "Debian …"), or the apt source it came from. It's a general rule about Debian and Ubuntu, never a list of package names.
- A product Compass already knows (SQL Server, PostgreSQL, nginx, OpenSSL…) is never hidden, wherever it came from, as for rpm today.
- On the next read, datadogmonitor's existing suggestions that turn out to be Ubuntu's own leave Discovered ▸ Software by themselves. Nothing a person already added, matched or discarded changes.

## Done when
- After datadogmonitor's next read, Discovered ▸ Software shows datadog-agent and amagent (and any other third-party package) from it, and none of Ubuntu's own fonts, libraries and tools.
- Its OS-package count rises accordingly.
- A test covers an Ubuntu package, a third-party deb, and a known product installed from Ubuntu's own repository.