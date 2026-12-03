---
id: 01M8WE8C9DKV5P7A7EW7F4MH2A
created: 2026-12-02T22:33:28.621345Z
updated: 2026-12-03T03:31:06.243125Z
type: task
title: 'Vulnerability titles (3 of 4): titles from outside services keep their wording but are tidied — references moved out, repeated names and trailing full stops removed, separators made consistent'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2387
sprint: s5b5ggc
blocked_by:
- 01M8WE844R79MRTSCFVAAYRZ6Q
comments:
- id: 01M8WZ9AEF70B46ERBZ6JWEHZ0
  author: Steve Vine
  at: 2026-12-03T03:31:05.295144Z
  text: |-
    Merged to main, 3 Dec 03:29 GMT: PR #2399, 86be8f538. No migration or API change.
    What you now see:
    - Titles from AWS, Azure, Google Cloud, Nessus (file or feed) and Collection feeds keep the service's own words. Nothing is reworded or re-cased.
    - A rule or control in front ("RDS.10 ", "SSM.3 "), CVE lists at either end and plugin IDs move into references. If nothing meaningful is left, the title is the first reference.
    - A name said twice is said once. There's no trailing full stop or doubled space, and parts are joined by one " – " separator.
    - The service's original wording shows as Source's title. Open vulnerabilities take the tidied title at the source's next read unless someone changed it; closed ones keep theirs.
    Examples:
    - "CVE-2026-74475 - linux-image-aws, linux-image-aws" → "linux-image-aws" (CVE in references)
    - "RDS.10 IAM authentication should be configured for RDS instances" → same words, RDS.10 in references
    - "Machines should have vulnerability findings resolved" (Azure) → unchanged
    - "Debian DSA-5678-1 : openssl - security update" → "Debian DSA-5678-1 – openssl – security update"
    - "lodash:  Prototype Pollution  (CVE-2019-10744)" → "lodash – Prototype Pollution"
    For you to decide:
    - An AWS package finding now reads as just the package name ("linux-image-aws"). That follows "keep their words, only tidy" literally, but the title no longer says what's wrong. If you'd like "linux-image-aws has a known flaw" for these, that's a small fix-forward.
    - Advisory IDs like "(USN-6543-1)" and "MS17-010:" stay in the title. Only CVEs, rule or control IDs and plugin IDs move out, and only from the ends.
    - A feed's preview still shows records before the tidy.
assignee: steve
label:
- improvement
priority: medium
task_status: review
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