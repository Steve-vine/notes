---
id: 01MAVFTM5HRKMCKM0NQRFXJVP0
created: 2026-12-27T10:13:04.305325Z
updated: 2026-12-27T10:30:46.061603Z
type: task
title: A disabled, long-unseen directory account doesn't overrule what the server agent reads on the server
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2738
sprint: shmmcvn
assignee: steve
label:
- bug
priority: medium
task_status: active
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