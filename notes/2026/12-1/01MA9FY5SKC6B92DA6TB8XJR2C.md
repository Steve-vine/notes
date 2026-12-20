---
id: 01MA9FY5SKC6B92DA6TB8XJR2C
created: 2026-12-20T10:28:40.883524Z
updated: 2026-12-20T15:16:02.172488Z
type: task
title: A discard rule warns before it discards software that is out of support, or that an entry in the register already is
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2648
sprint: szastez
comments:
- id: 01MA9R2952YGK4DK6ZREX6KGN9
  author: Steve Vine
  at: 2026-12-20T12:50:44.002024Z
  text: |-
    Built and merged: PR #2637 (squash aa3672851), 20 Dec.

    What changed:
    - A discard rule's preview shows a warning above its list, on Discovered ▸ Software ▸ Rules, in the Apply window and on each rule Polaris suggests. It reads e.g. "1 of these is out of support, on a technology asset" or "3 of these look like SFT-62, SFT-65, already in the register". Each affected row is marked "Out of support since …" or "Looks like SFT-62".
    - "Looks like" means the same product in this or another version, not just a similar name.
    - Saving a discard rule that would take out-of-support software on a technology asset asks first: you choose Discard anyway. Software only on devices warns without asking. Renaming a rule or switching it off and on doesn't ask again; changing what it matches does.
    - Polaris no longer suggests such a discard. It flags the software for a person to match or add instead. In chat it can pass Discard anyway through the existing add/change rule tools, and its preview reports the warning. No new Copilot tool.
    - The IA brief explains the warning.

    Tests: backend preview counts and row marks; when saving asks (and when it doesn't); Polaris drafts turning into flags. Front end: the warning, the marks, the Discard anyway step, devices-only saving. Unit suite (6,172), related integration files, static checks, drift and screen conventions all pass.

    What to check (after release, production): preview a discard of names starting "Microsoft Visual C++". Expect 2 out of support (2005, 2008), which uses the same support dates Discovered ▸ Software shows. The "looks like SFT-62 / SFT-65" count may come out below 3: "2015-2019" may not count as the same product as SFT-62's "2015-2022" under Compass's existing matching. If it doesn't, say so and I'll widen it.
- id: 01MAA0CAZWNYRKAHC3JA5559VH
  author: Steve Vine
  at: 2026-12-20T15:16:02.172296Z
  text: |-
    Pre-UAT on staging (0ebcb9987, 20 Dec ~15:30 UTC), E2E Test Company, as E2E Admin A: **Passed** (one part couldn't be checked, below).
    - Discovered ▸ Software ▸ Rules Polaris suggests ▸ "Visual Studio components" (a discard) shows above its list: "Check before you discard — 1 of these is out of support, on a technology asset. Discarding hides software from out-of-support counts, Software ▸ Security and approval. Match or add these instead, or narrow the rule…". The row "Microsoft Visual Studio 2010 Tools for Office Runtime 10" is marked "Out of support since 14 Jul 2020".
    - Keep opens "Keep Polaris's rule" with the same warning. Save rule then asks "Discard software that is out of support? — This rule would discard software that is out of support on a technology asset…", with Back / Discard anyway. I pressed Back then Cancel; nothing was saved (Rules stayed at 1).
    - Couldn't check: the "looks like SFT-x, already in the register" warning, because none of E2E's proposals match register software; and the devices-only warning without asking. Both are covered by tests. On production, Steve should preview a discard of names starting "Microsoft Visual C++" (expect 2 out of support, and the SFT-62 / SFT-65 lookalikes).
    Screenshots: ~/compass-uat/141/COM-2648/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found on production, 20 Dec 2026, reviewing the software rules on Discovered ▸ Software.

## What's wrong
A discard rule matched by name sweeps up a whole family, including the old versions that matter most, and nothing on screen says so. On production the rules discarded:
- **Out-of-support software on servers, with no entry left to show it:** Visual C++ 2005 (1 server) and 2008 (4), ODBC Driver 11 (1) and 13 (4) for SQL Server, .NET Core 1.0/1.1 hosting (1), ASP.NET MVC 3 and Web Pages (1), and the PHP 5.3–5.6 cache extension (2 servers, the only sign of PHP 5 there).
- **Software the register already tracks:** Visual C++ 2015-2019 and 2022 Redistributable (SFT-62 is 2015-2022) and Visual C++ 2010 Runtime (SFT-65 is 2010), discarded instead of matched.

Out-of-support counts, the Software ▸ Security tab and approval all miss them. Polaris's suggested rules can do the same.

## What people see after the change
- A discard rule's preview, on the Rules tab and on each rule Polaris suggests, says above its list: "n of these are out of support" and "n look like SFT-x, already in the register", and marks each such row.
- Saving a discard rule that would discard out-of-support software on a technology asset asks the person to confirm ("Discard anyway"). On devices only, it warns and doesn't ask.
- Polaris, drafting rules, doesn't propose a discard that would take out-of-support software on a technology asset, or software of the same product as a register entry. It proposes a match (or an add) for those, or flags them.

## Done when
- [ ] Previewing a rule that discards names starting "Microsoft Visual C++" on production says 2 are out of support (2005, 2008) and 3 look like SFT-62 / SFT-65, and marks those rows.
- [ ] Saving such a rule asks for confirmation. A devices-only discard warns without asking.
- [ ] Polaris's drafted rules: a discard proposal that would take out-of-support software on a technology asset is dropped or turned into a match/add (test).
- [ ] IA brief / rules help text says what the warning means.

## Notes
- Product-of-the-same-family check: the same product (ADR 0197) or the same name and major as an entry. Not a fuzzy guess.
- Independent (preview response gains two counts and a per-row mark: that's an API change, so **on the chain** if it lands with the other sprint 141 chain tasks).
- **Don't start yet**: log-only session; Steve gives the word.