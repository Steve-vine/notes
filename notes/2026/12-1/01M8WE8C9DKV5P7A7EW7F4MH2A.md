---
id: 01M8WE8C9DKV5P7A7EW7F4MH2A
created: 2026-12-02T22:33:28.621345Z
updated: 2026-12-02T22:33:42.687497Z
type: task
title: 'Vulnerability titles (3 of 4): titles from outside services keep their wording but are tidied — references moved out, repeated names and trailing full stops removed, separators made consistent'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2387
sprint: s5b5ggc
blocked_by:
- 01M8WE844R79MRTSCFVAAYRZ6Q
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**Stacked on task 2.** Steve's choice (2 Dec): keep the scanner's words, so they still match what people see in the scanner, and only tidy them. **Never rephrase or re-case them**, so acronyms and product names stay intact.

## The tidy rules (general, one function for every outside source)
They apply to AWS, Azure, GCP, Nessus, Collection feeds (Aikido and others) and uploaded files:
1. **References out of the title**, into the references field:
   - a leading control or rule ID ("RDS.10 ", "SSM.3 ")
   - leading or trailing CVE lists ("CVE-2024-1 · CVE-2024-2 - …")
   - plugin IDs
   - what's left must still say something; if nothing is left, the title is the first reference
2. **Repeats collapsed:** "linux-image-aws, linux-image-aws" → "linux-image-aws".
3. **No trailing full stop**, no doubled spaces, and one separator style (" – " between the problem and the package, not a mix of "·", " - " and ":").
4. Nothing else changes. Azure's "Machines should have …" stays as Azure words it.

The original is always kept as **Source's title** (COM-2385).

- **ADR 0147 §9:** the rules are general and know no service. A source-specific shape that needs more goes in that feed's configuration, never in code.
- Open vulnerabilities from these sources take the tidied title at their next read, unless a person edited it.

## Done when
- With staging's data, AWS titles lose their CVE lists and repeated package names, and keep the rest of their wording.
- An "RDS.10 …" title keeps its words with RDS.10 in references.
- Nessus and Aikido titles are unchanged apart from the tidy.
- The source's title is shown on each.
- A test checks the rules against a set of real titles from each source.