---
id: 01MACFDTR1AGW4HSBA22JXH9HD
created: 2026-12-21T14:17:28.577317Z
updated: 2026-12-22T10:55:09.792669Z
type: task
title: '[4.2] A shared version lookup table reads each source''s version as Compass''s standard version and release line, or says it can''t'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2673
sprint: shmmcvn
blocked_by:
- 01MACFDFQ0Q9PX4DAWK63TWB9E
comments:
- id: 01MACJX9V9V86JRQHVMH8S2KDN
  author: Steve Vine
  at: 2026-12-21T15:18:21.289683Z
  text: Track 2 (software and matching). Built by the Track 2 builder started 21 Dec.
- id: 01MACVDMF52V9MN0S8GEWBEMED
  author: Steve Vine
  at: 2026-12-21T17:47:05.061718Z
  text: |-
    Merged in PR #2653 (4046fe40c). Migration 1059_software_version_rules.

    What changed:
    - Compass reads each product's reported version by rule, as a standard version and a release line. For example, Python on Windows "3.11.9150.0" reads 3.11.9 on line 3.11, a .NET SDK 8.0.4xx is runtime line 8.0, macOS 15.7 is line 15, and Windows and SQL Server builds read as their releases. The shared table is data shipped with Compass, and each company can add its own rules.
    - A version no rule can read is "Can't compare", with the reason, never a guess. For example, VS Code's four-part installer numbers can't be compared.
    - A product's window shows, for each machine, the version as reported and how it reads, or why it can't be compared.
    - Discovered ▸ Products has a new "Versions to read" list: a product's versions from one source that nothing can read, the most machines first. "Propose a rule" opens a window that previews what the rule changes.
    - The benchmark (38 known cases from ADR 0203 §10) runs in CI and on every preview and approval. A rule that gets a case wrong can't be approved; this applies to title rules too.
    - Polaris can propose and preview version rules and run the benchmark.

    Calls made:
    - Matching in Vulnerabilities doesn't use the table yet. Inference does that in COM-2676, so no findings moved with this.
    - The queue items for advisories whose versions don't map to a line, and for source-versus-inference disagreements, wait for COM-2676 and COM-2671.
- id: 01MAEP83F07SXV0CZETTF6T29M
  author: Steve Vine
  at: 2026-12-22T10:55:09.792462Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed for what E2E shows.

    Steps and what I saw:
    - Discovered ▸ Products has a "Versions to read" list (0 in E2E, so nothing to propose a version rule from).
    - The product window for Oracle · Java SE:
      - "In Compass's map · the Security Feed files it as oracle:jre, oracle:jdk".
      - On each of its 4 machines it shows the reported and the read version: "Java 8 Update 381 · 8.0.3810.9 · Reads 8.0.3810.9 · line 8.0 · Fake Intune (staging test, COM-2502) · Devices".
    - The Polaris tools for version rules and the benchmark are now in Polaris's list. I didn't run them.

    COM-2688 (from the COM-2675 dry run): Windows 11 versions 23H2 / 24H2 / 26H2 aren't read as release lines ("24H2 isn't shaped as shared's rule reads"). That may belong with the version lookup here.

    Screenshots: ~/compass-uat/sprint-144/COM-2673/
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 4: software as layers.** Needs [4.1]. On the chain.

**Why**
Numbering and release-line problems caused **253 of the 314 reviews** in the 30-day count (macOS 217, plus SQL Server). Examples:
- Intune reports ".NET 1.104", and Compass should read it as 1.104.0.0.
- Windows reports Python as "3.11.9150.0", which means 3.11.9.
- An advisory names SDK "before 10.0.402", which catches patched runtimes.
- macOS 15.7 is judged against a 26.x fix.

**Done when**
- For each product, and each source where it differs, rules turn the reported version into the **standard version**. For example: "pad to four parts", or "Python on Windows: third part ÷ 1000 is the patch".
- Rules also say which **release line** a version is on (runtime 8.0 for SDK 8.0.4xx; macOS line 15), and how an advisory's versions map (SDK ↔ runtime).
- Mostly rules, with explicit rows only where there's no pattern. Compass ships a curated, shared table, generalising today's hand-kept Windows releases table, and a company can add its own. It's data, never code.
- A version no rule can read is **"Can't compare"**, with the reason (VS Code's installer number "1.0.150.0", for example), never guessed.
- Polaris proposes rules for new numbering, and a person confirms them. Every rule change runs against the benchmark ([5.3]) before it applies.

**Keeping the table up to date (added 21 Dec 2026)**
- **The maintenance queue** (shared with the product map in [4.1]) lists the version items that need a person, sorted by how many machines each affects:
  - versions no rule can read ("Can't compare");
  - advisories whose affected or fixed versions don't map to a release line, or name a different numbering (SDK versus runtime);
  - disagreements between a detecting source and inference on the same machine and product.
- **Polaris tools:** list the queue; propose a numbering or release-line rule, with the evidence (every version of that product seen in the estate and from which source, plus the vendor's numbering or release notes); **preview** what the rule changes (versions newly readable, findings that move from Possible to Confirmed or disappear); **run the benchmark**; approve; reject with a reason.
- **A rule that breaks a benchmark case can't be approved.** The preview names the case it breaks.
- Matching stays **by rule, never by AI**: Polaris only writes and proposes rules, and the judgement is deterministic and repeatable.
- **Nothing applies without approval** by a person with the Inventory admin right (or the Vulnerabilities admin right), recorded in Activity as "via Polaris". A scheduled pass may draft proposals but never approve.
- **The shared table** is curated through Compass releases. Company rules are maintained in-app through Polaris. A company rule can be put forward to join the shared table.
- Each rule shows who approved it, when, its evidence, and the findings it has affected since, so a bad rule can be found and withdrawn. Withdrawing a rule re-judges what it touched.