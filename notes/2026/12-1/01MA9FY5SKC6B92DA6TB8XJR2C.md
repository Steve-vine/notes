---
id: 01MA9FY5SKC6B92DA6TB8XJR2C
created: 2026-12-20T10:28:40.883524Z
updated: 2026-12-20T11:32:56.270361Z
type: task
title: A discard rule warns before it discards software that is out of support, or that an entry in the register already is
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2648
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: active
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