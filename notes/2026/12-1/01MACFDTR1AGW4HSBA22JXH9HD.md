---
id: 01MACFDTR1AGW4HSBA22JXH9HD
created: 2026-12-21T14:17:28.577317Z
updated: 2026-12-21T16:11:57.723963Z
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
assignee: steve
label:
- feature
priority: high
task_status: active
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