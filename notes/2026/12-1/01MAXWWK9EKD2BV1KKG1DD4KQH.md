---
id: 01MAXWWK9EKD2BV1KKG1DD4KQH
created: 2026-12-28T08:39:49.294117Z
updated: 2026-12-28T10:06:11.891979Z
type: task
title: 'With the earlier software rules off, nothing is lost: a server''s support counts all its installed software, Known exploited needs no register entry, and Not tracked titles stay hidden'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2745
sprint: shmmcvn
comments:
- id: 01MAY01X2V2DHACH1FD43DPHPH
  author: Steve Vine
  at: 2026-12-28T09:35:08.890835Z
  text: |-
    Merged: PR #2737 (https://github.com/RootCause-IT/compass/pull/2737), main 77e4c488c. Independent: no migration, no API change. Not deployed and not released.

    What changes once it's live:
    1. A server's support counts all the software installed on it. That includes software no Software entry has, read the same way its row on the Software tab is read: the provider's dates, or else the lifecycle lookup. The reason names the software without an SFT reference, for example "Out of support: SQL Server 2012, ended 2022-07-12". Three things don't count: a product the catalogue marks Not tracked, a title that was discarded earlier, and a product its catalogue entry already counts. Where an entry has the software, its figure is unchanged.
    2. Known exploited needs no register entry. If the software map gives a server's title a product carrying the advisory's Security Feed name, the version on that server is judged exactly as a linked entry's would be (known exploited, a fix stated, definitely affected). It raises one vulnerability per CVE per server and closes it when the server reports the fixed version. Software a linked entry already covers stays with that entry's link, so you never get a second one. The vulnerability names the entry the software is installed as, or else the product's catalogue entry.
    3. Not tracked titles no longer appear under "Not in Software register", in the rows or the count.

    What to expect on production:
    - Some servers will newly read Out of support: those with software past its end of support that nobody entered. These are the assets whose Software tab "Out of support" view contains rows marked "Not in the Software register".
    - Some servers will newly read Not recorded: those whose only gap is software with no published dates that isn't in the register. Recording that software's support, or marking the product Not tracked, settles it.

    ADR 0150 and 0199 now have amendments describing this. New tests cover each "Done when" point, with every earlier rule off. All checks are green.
- id: 01MAY1TH5WZZK2S8Z7HA4BRPBA
  author: Steve Vine
  at: 2026-12-28T10:06:04.476289Z
  text: |-
    Pre-UAT on staging 8adadb5b8 (28 Dec, 10:05; deploy, smoke check and Browser smoke 44/44 green): PASSED, with one limit.
    - Benchmark: all 217 cases pass, none broken.
    - Test Company support matches the baseline. AST-11 MPUSASQLDS still reads Out of support (SQL Server 2012 and 1 more), and one asset carries out-of-support software, so nothing changed that shouldn't have.
    - Couldn't check: staging has no agent servers reporting software that has no Software entry, so the new counting can't be seen here. After release, Steve should look at production's support counts against the 28 Dec baseline (In 28 · Extended 30 · Not recorded 41 · Out of support 87). Claude will compare them.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found 28 Dec 2026, checking what switching off the earlier software rules would lose** (after COM-2682, v0.66.0). Moneypenny has 257 earlier rules, 250 on. The software move shows the map and catalogue cover every one: 151 moved, 78 needed nothing, 28 checked. But three things still hang on rules creating Software register (SFT-) entries, so switching them off would quietly lose them.

## What's wrong (what a person would see after switching the rules off)
1. **A server's support state misses new software.** The asset's Out of support badge counts only software with a register entry: typed, claimed by discovery, or a catalogue entry (`core/inventory_support.py:installed_on`). Newly found server software that no rule adds shows **Out of support on its own row** of the Software tab (`installedSoftware.ts`, `supportFromDates`), while the asset still reads **In support**. Example: a new SQL Server or Windows Server release with no catalogue entry.
2. **Known exploited needs a register entry.** With raising inferred findings off (production today), Known exploited is raised only for SFT entries with a confirmed product link (`core/security_feed/advisory_match.py:raise_for_company`). Software known only through the map raises nothing.
3. **Discarded titles come back.** An old Discard rule hid a title from the "Not in Software register" rows and count (`SoftwareDiscoveryDismissal`). A product the catalogue marks **Not tracked** still shows there.

## Fix (ADR 0203: software in two layers, installed automatic and never triaged)
1. **A technology asset's support** reads every piece of software installed on it, as the Software tab's rows already do: its product through the live software map, and that product's support (catalogue entry and release lines first, then the lifecycle lookup). Not tracked products don't count. The reason names the software, as today. ADR 0150's "worst of its own and everything installed" stays; this makes "installed" mean everything the asset reports.
2. **Known exploited (ADR 0199)** is raised for installed software whose product the map gives and whose product has the advisory's Security Feed name. A known-exploited advisory that definitely affects the installed version, with a fix stated, raises one per CVE per server whether or not that software has its own register entry. It is still not inference: "definitely affects" as today. It closes as today. No duplicate where an SFT link already raises it.
3. **"Not in Software register" rows and count** leave out titles whose product the catalogue marks Not tracked, as discarded titles were left out.
- Configuration, not per-product code (ADR 0147 §9). Keep every existing figure where a register entry already exists.

## Done when
- On a test company with **every earlier rule switched off**, a server running software no entry covers reads its correct support. Out of support, with the reason naming that software, shows where the product's release is out of support.
- A known-exploited advisory affecting it is raised once, named and closed as today.
- Not tracked titles don't appear among "Not in Software register".
- The figures for assets whose software already has entries are unchanged (the benchmark and the existing support tests).
- Then Steve can switch off all 257 earlier rules on production.

Probably independent (no migration). If it needs an API change, it joins the chain.