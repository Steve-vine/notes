---
id: 01MAXWWK9EKD2BV1KKG1DD4KQH
created: 2026-12-28T08:39:49.294117Z
updated: 2026-12-28T08:40:06.627203Z
type: task
title: 'With the earlier software rules off, nothing is lost: a server''s support counts all its installed software, Known exploited needs no register entry, and Not tracked titles stay hidden'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2745
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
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