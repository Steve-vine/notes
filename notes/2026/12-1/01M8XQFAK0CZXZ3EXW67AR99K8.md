---
id: 01M8XQFAK0CZXZ3EXW67AR99K8
created: 2026-12-03T10:33:47.872413Z
updated: 2026-12-03T10:34:00.25446Z
type: task
title: 'An Ubuntu or Debian server''s own packages stay out of Discovered ▸ Software: only software someone added (datadog-agent, amagent…) is suggested, not hundreds of fonts, libraries and tools Ubuntu supplies'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2397
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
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