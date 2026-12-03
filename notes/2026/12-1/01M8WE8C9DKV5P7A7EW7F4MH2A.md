---
id: 01M8WE8C9DKV5P7A7EW7F4MH2A
created: 2026-12-02T22:33:28.621345Z
updated: 2026-12-03T04:45:13.804162Z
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
- id: 01M8X3H2PCZZFJVNJAG75XXN0M
  author: Steve Vine
  at: 2026-12-03T04:45:13.80397Z
  text: |-
    Pre-UAT: **Passed** for Nessus. **Couldn't check** AWS, Security Hub (RDS.10), Azure and Aikido. Staging 86be8f538, E2E Test Company, as E2E Admin A.

    **What I did:** wrote a Nessus file "COM-2387 pre-UAT title tidy scan" with one made-up host, preuat-tidy-01.e2e.example (192.0.2.61), and eight plugins. I uploaded it in Vulnerabilities, Import, Nessus file. The host waited on Unmatched, and I placed it on "COM-2384 pre-UAT app server".

    | Nessus said | Compass's title | References |
    |---|---|---|
    | Debian DSA-5678-1 : openssl - security update | Debian DSA-5678-1 – openssl – security update | Plugin 990101, CVE-2024-2511 |
    | SSL Certificate Cannot Be Trusted. | SSL Certificate Cannot Be Trusted | Plugin 990102 |
    | Apache 2.4.x < 2.4.60 Multiple Vulnerabilities (CVE-2024-38475) | Apache 2.4.x < 2.4.60 Multiple Vulnerabilities | Plugin 990103, the CVE |
    | lodash:  Prototype Pollution  (CVE-2019-10744) | lodash – Prototype Pollution | Plugin 990104, the CVE |
    | CVE-2024-6387 · CVE-2024-6409 - openssh-server, openssh-server | openssh-server | Plugin 990105, both CVEs |
    | MS17-010: Security Update for Microsoft Windows SMB Server (4013389) (ETERNALBLUE) | MS17-010 – Security Update for … (ETERNALBLUE) | Plugin 990106 |
    | CVE-2024-3094 | CVE-2024-3094 (nothing else left, so the first reference) | Plugin 990107, the CVE |
    | Ubuntu 22.04 LTS : libxml2 vulnerabilities (USN-6543-1). | Ubuntu 22.04 LTS – libxml2 vulnerabilities (USN-6543-1) | Plugin 990108 |

    - **Nessus titles changed only by the tidy:** passed. Nothing was reworded or re-cased; the advisory IDs stayed in the title. (01, 03, 04)
    - **Source's title shown:** passed. Each vulnerability's page shows Nessus's original wording. VUL-115, for example, shows "Source's title: CVE-2024-6387 · CVE-2024-6409 - openssh-server, openssh-server". (05) The exception is VUL-114, which shows none because Nessus's wording differed only by the full stop.
    - **Next read follows, a hand edit doesn't:** passed. I hand-edited VUL-117's title to "COM-2387 pre-UAT hand-edited: libxml2 is out of date". Then I imported a second read of the same host, in which plugin 990104 had become "lodash:  Prototype Pollution in zipObjectDeep  (CVE-2019-10744)". After it:
      - VUL-118 read "lodash – Prototype Pollution in zipObjectDeep";
      - VUL-117 kept its hand-edited title, with Nessus's wording as Source's title. (06, 07)
    - **AWS titles (CVE lists, repeated package names), "RDS.10 …", Aikido:** Couldn't check. E2E Test Company has no cloud or Collection feed connection. Steve: look at an AWS package finding and an RDS.10 finding after the next cloud read on staging or production, and an Aikido feed vulnerability.

    One wording thing for Steve:
    - Vulnerabilities, Unmatched: opening a target's findings says "What Nessus reported, as it said it." The list below it now shows the tidied titles, not Nessus's own words. (03-unmatched-findings.png)

    Screenshots and both .nessus files: ~/compass-uat/sprint-136/COM-2387/.

    Test data left:
    - target preuat-tidy-01.e2e.example, placed on "COM-2384 pre-UAT app server" (an existing asset, left in place);
    - VUL-114 to VUL-121 on that asset;
    - two Nessus imports: "COM-2387 pre-UAT title tidy scan" and "… (second read)".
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