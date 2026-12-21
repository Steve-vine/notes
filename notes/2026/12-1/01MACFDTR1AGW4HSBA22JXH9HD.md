---
id: 01MACFDTR1AGW4HSBA22JXH9HD
created: 2026-12-21T14:17:28.577317Z
updated: 2026-12-21T14:20:38.689116Z
type: task
title: '[4.2] A shared version lookup table reads each source''s version as Compass''s standard version and release line, or says it can''t'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2673
sprint: shmmcvn
blocked_by:
- 01MACFDFQ0Q9PX4DAWK63TWB9E
assignee: steve
label:
- feature
priority: high
task_status: todo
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