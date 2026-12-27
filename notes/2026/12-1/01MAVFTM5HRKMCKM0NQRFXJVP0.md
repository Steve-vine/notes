---
id: 01MAVFTM5HRKMCKM0NQRFXJVP0
created: 2026-12-27T10:13:04.305325Z
updated: 2026-12-27T17:07:18.188958Z
type: task
title: A disabled, long-unseen directory account doesn't overrule what the server agent reads on the server
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2738
sprint: shmmcvn
comments:
- id: 01MAVHPSMD16575ABHB8HM6M70
  author: Steve Vine
  at: 2026-12-27T10:45:55.981264Z
  text: |-
    PR #2725: https://github.com/RootCause-IT/compass/pull/2725 (auto-merge on). Independent: no migration, no API change.

    - When the server agent reads a server's operating system off the machine, an Active Directory account no longer adds a second operating system if the account is disabled, hasn't signed in for 90 days, or last signed in before the system the agent reads was installed. Its value still shows under "other sources say" in the Specification, marked stale with the reason ("Active Directory (stale: account disabled)").
    - The next directory read or agent read removes an installation that came from the directory alone. So once this is on production, MPLonServWebVM should lose SFT-2 and its waiting update.
    - An enabled, current account that disagrees still raises a waiting update. It now names the right source ("Active Directory reports …").
    - Support reason: it isn't stored. It is worked out on each read. The ".NET 10 (SFT-29), ended 2019-12-23" line came from the .NET catalogue entry reading the 2.2 release line that the Software move had copied onto it from .NET Core 2.2 (SFT-232). The same install was counted twice. Now an install that has its own Software entry is named only by that entry.
    - Integration tests cover a disabled account, an enabled account not seen for a long time, an account that last signed in before the install, an enabled current account that disagrees, and removal of an earlier installation found by discovery. Unit suite and the related integration files pass locally.
    - Staging: E2E Test Company has no directory or agent servers seeded. Seeding one disabled directory server (says 2012 R2, last signed in years ago) with agent facts for 2019 would show the behaviour.
- id: 01MAVTHVG8CD0Q9Q764E6E9Q1C
  author: Steve Vine
  at: 2026-12-27T13:20:31.240177Z
  text: |-
    Pre-UAT on staging 25d06520a (deploy, smoke check and Browser smoke green, which covers every screen and tab), E2E Test Company — **Couldn't check (needs production data)**.
    - E2E has no directory servers with a disabled or long-unseen account behind an agent server, so the precedence can't be shown here. Its three agent servers (Windows Server 2019 Datacenter, Rocky Linux 9.9, Ubuntu 24.04.5) still read their operating systems as before.
    Steve / after release: open MPLonServWebVM (AST-29) after its next directory or agent read — Windows Server 2012 R2 (SFT-2) should be gone from installed software, the directory's value shown under "other sources say" marked stale (account disabled), no waiting update labelled "Server agent", and its support reason no longer naming .NET 10 (SFT-29).
- id: 01MAW7H3HCA8EXB40H19W04JS8
  author: Steve Vine
  at: 2026-12-27T17:07:18.188747Z
  text: |-
    Production, v0.64.0, after a directory read at 16:58 on 27 Dec: Passed. MPLonServWebVM (AST-29):
    - Windows Server 2012 R2 (SFT-2) is no longer listed as installed. Only Windows Server 2019 (SFT-5) shows.
    - The waiting update has gone.
    - The directory's 2012 R2 / 6.3 (9600) shows only under "other sources say", marked "Active Directory (stale: account disabled)".
    - The support reason now names .NET Core 2.2 (SFT-232), not .NET 10.
    - Open vulnerabilities dropped from 111 to 110 (High from 7 to 6).
assignee: steve
label:
- bug
priority: medium
task_status: done
---
## What's wrong (seen on production, Moneypenny, 27 Dec)

MPLonServWebVM (AST-29) reports through the server agent as **Windows Server 2019 Standard, 10.0.17763.9625**. The agent also says it was installed 2024-02-15 and last updated 2026-12-23.

Its Active Directory computer account is a leftover from an earlier build with the same name:
- the account is **disabled**;
- it sits in *Servers ▸ Disabled Servers*;
- it last signed in about 11 years ago (it joined 2015-09-21);
- it still says **Windows Server 2012 R2 Standard, 6.3 (9600)**.

Even so, the directory's value is used as if it were current:
1. **Windows Server Standard 2012 R2 (SFT-2)** is listed as installed on the asset, "found by discovery", beside Windows Server 2019 (SFT-5). It counts toward the asset's support and its findings.
2. A waiting update on the asset says *"Server agent reports Windows Server 2012 R2 Standard"*. The agent never said that. The value is the directory's, so the label names the wrong source.

## What should happen
- When the server agent reads the operating system off the machine itself, that is what the asset runs. ADR 0203: the machine's own report is the stronger evidence.
- A directory account's stored attribute must not add a second operating system when:
  - the account is disabled;
  - it hasn't signed in for longer than a set time;
  - or the agent's reading is newer.
- The directory's differing value may still show under "other sources say" in the Specification, marked stale.
- A waiting update names the source that actually reported the value.
- Keep it general: precedence goes by source and freshness, never by a named service.

## Done when
- For a server whose agent reports 2019 while a disabled or long-unseen directory account says 2012 R2:
  - only 2019 is listed as installed;
  - no 2012 R2 software entry comes from discovery;
  - no 2012 R2 waiting update appears.
- A waiting update that does arise names its true source.
- Integration tests cover three cases:
  - a disabled account;
  - an enabled account that hasn't signed in for a long time;
  - an enabled, current account that disagrees. This one still raises a waiting update, naming the directory.
- On staging, E2E Test Company shows the behaviour on a seeded server.
- After release, MPLonServWebVM on production no longer lists SFT-2.

## Also seen on the same server (small)
The asset's support reason reads *"Out of support: .NET 10 (SFT-29), ended 2019-12-23, and 10 more"*. That reason is wrong:
- MPLonServWebVM is not on SFT-29.
- .NET 10 is in mainstream support until 2028.
- 2019-12-23 is when .NET Core 2.2 (SFT-232) ended, and the Software move took 2.2 out of SFT-29.

The stored reason wasn't refreshed when software moved between entries. The verdict, Out of support, is still right.

Fix: recompute an asset's support reason when an installed entry is moved, merged or re-filed, so it names the entry that actually sets it.