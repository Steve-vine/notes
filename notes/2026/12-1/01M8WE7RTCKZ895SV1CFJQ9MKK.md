---
id: 01M8WE7RTCKZ895SV1CFJQ9MKK
created: 2026-12-02T22:33:08.684061Z
updated: 2026-12-03T04:44:53.998801Z
type: task
title: 'Vulnerability titles (1 of 4): one naming standard — the title names the problem in sentence case, with no system, reference or full stop; references get their own field beside it; the source''s own title is kept'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2385
sprint: s5b5ggc
comments:
- id: 01M8WNSNCBTN7CMDBVQYEE5RPH
  author: Steve Vine
  at: 2026-12-03T00:45:15.018813Z
  text: |-
    Merged to main, 3 Dec ~00:50 GMT: PR #2394. Migration 0993_vulnerability_references; the API now gives a vulnerability's references and the source's title. No titles have changed yet (that's COM-2386/2387/2388).
    What you now see:
    - Beside each vulnerability's title in the Register, its references: the check, the scanner's rule or control, the plugin, and the CVEs. This works in the flat list and in Group by issue, where a grouped issue reads as its title with its references beside it.
    - On a vulnerability's page, the references sit under the title, and a CVE opens its NVD entry. The CVEs line has moved there from the Details card.
    - "Source's title" shows under the title when a source worded the problem differently, on the vulnerability's page and the portal's.
    - The Register's search finds a vulnerability by any reference (CHB-13, RDS.10, a plugin number, a CVE) or by a source's own title.
    - Recording or editing a vulnerability has an "Other references" field. A CVE typed there joins its CVEs. The CSV export has an "Other references" column.
    - Polaris shows and searches references and the source's titles, can record and edit references, and states the title standard when it records or edits a title.
    - Existing records were filled in where the source had a reference: server checks' CHB/CHC, Nessus plugins, Security Hub controls, Google Cloud categories and Collection feeds' issue. Each sighting keeps the source's own title.
    - The standard is written into the brief (Screen conventions, "A vulnerability's title") and an ADR 0129 amendment: the title names the problem, in sentence case, with no system name, no reference and no trailing full stop.
    Choices made: references a scanner reports are added and kept, while a hand-recorded vulnerability's references change only by hand. Azure assessment keys and AWS resource ARNs aren't treated as references, because they identify a finding rather than name a check.
- id: 01M8X3GFBE04FETVE6ZYSJWWPP
  author: Steve Vine
  at: 2026-12-03T04:44:53.998633Z
  text: |-
    Pre-UAT: **Passed**, except Polaris (Couldn't check). Staging 86be8f538, E2E Test Company, as E2E Admin A.

    - **References beside the title, Register flat view:** passed. Version-match rows read e.g. "The libxml2 2.9.14+dfsg package has a known flaw  CVE-2025-49796"; Nessus rows show "Plugin 990105 · CVE-…"; server checks show "CHB-13". (02-flat-list-libxml2.png)
    - **Group by issue:** passed. "System drive isn't encrypted  CHB-13"; the company-wide SSH Terrapin issue shows its CVE beside the title. (01-search-chb13-grouped.png)
    - **On the vulnerability's page:** passed. VUL-104 shows CVE-2026-92824 under the title, linking to its NVD entry, and "Source's title: A flaw was found in libmodulemd". (03-vul104-page.png)
    - **Search:** passed. It finds a vulnerability by:
      - a check ("CHB-13" gives VUL-81 alone);
      - a reference recorded by hand ("PT-07" gives VUL-113);
      - a plugin ("Plugin 9901" gives the eight vulnerabilities from my Nessus file);
      - a source's title ("found in libmodulemd" gives VUL-102–104, whose own titles don't contain those words). (06-search-pt07.png)
    - **Recording and editing:** passed. Record a vulnerability has "Other references". I recorded VUL-113 "COM-2385 pre-UAT admin page is exposed" (company-wide, low) with PT-07 and CVE-2024-3094 typed there, and the CVE moved into its CVEs. Editing it, I added PT-08 and CVE-2023-48795 the same way; the page then read "PT-07 PT-08 CVE-2023-48795 CVE-2024-3094". (04/05/07/08-*.png)
    - **CSV export:** passed. It has an "Other references" column (VUL-113: "PT-07 PT-08"; the pen-test ones PT-01/02/03). (09-export.csv)
    - **Existing records filled in:** passed. Older records carry their references: VUL-5 "Plugin 187315", server checks CHB-13/22/31/34/17, VUL-89 CHC-28.
    - **Polaris showing, searching and recording references, and stating the standard:** Couldn't check, as it needs Polaris's AI provider. Steve: ask Polaris to find "CHB-13", and to record a vulnerability with a reference.
    - **The portal's Source's title:** not checked. The E2E Asset Owner's system has no vulnerability whose source worded it differently.

    Small things for Steve to judge, not failures:
    1. Record a vulnerability's Title field has no hint stating the standard. The pen-test Add a finding form does have one ("Name the problem in sentence case…").
    2. The hint under "Other references" reads differently when recording ("Optional. A check, a scanner's rule or a plugin, never in the title.") and when editing ("A check, a scanner's rule or a plugin: CHB-13, RDS.10").
    3. When the source's wording differs only by a trailing full stop, no Source's title is shown. For example, VUL-114 "SSL Certificate Cannot Be Trusted", where Nessus said "…Trusted.". That looks deliberate.

    Screenshots: ~/compass-uat/sprint-136/COM-2385/. Test data left: VUL-113.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Parent of the titles series.** Likely **on the chain**: references become a field of their own, shown and searched in the API. Decided by Steve, 2 Dec, testing production: *keep outside services' wording but tidy it* (option a), and don't rewrite it.

## Why
Each source names vulnerabilities its own way, so the Register reads unevenly. Today's styles:
- Compass checks: "mpwxautomate… runs .NET 8, which stopped being supported on 10 November 2026."
- Server agent: "System drive isn't encrypted (CHB-13)"
- Pen test, in Title Case: "Weak and Obsolete SSL/TLS Protocols and Ciphers"
- AWS: "CVE-… · CVE-… - linux-image-aws, linux-image-aws", "RDS.10 …"
- Azure, as a desired state: "Machines should have…"
- GCP: "Os vulnerability: CVE-…"
- Nessus plugin names
- Aikido's own titles, or wording invented in the feed's settings

The differences are: problem vs desired state vs bare ID; sentence vs Title Case; system names; references inside the title; full stops, repeated names and mixed separators.

## The standard
- **The title names the problem**, in **sentence case**, with:
  - **no system name** (COM-2373)
  - **no reference**: no check ref, rule ID, plugin ID or list of CVEs
  - **no trailing full stop**
  - Examples: ".NET 8 is out of support", "System drive isn't encrypted", "Microsoft Defender is off or out of date", "OpenSSL 3.0.2 has a known flaw".
- A single CVE may stay in the title only when the CVE *is* the issue and there's nothing better to call it.
- **References are a field of their own**: the check (CHB-13, CHC-188), the scanner's rule or control (RDS.10, a Nessus plugin, an Aikido rule) and the CVEs.
  - Shown beside the title in the Register, grouped by issue, and on the vulnerability's page.
  - **Searchable** with the Register's text search, so "CHB-13" or a CVE still finds it.
- **The source's own title is kept** as "Source's title" on the vulnerability, so what the scanner called it is never lost. It's also searchable.
- **Outside services' wording is kept, only tidied** (task 3). Compass doesn't rephrase them.
- A title a person has edited by hand is never overwritten. Open vulnerabilities take the new title at their next read; closed ones keep theirs (COM-2312's rule).

## Also
- Write the standard into `brief/` (Vulnerabilities, and Screen conventions → "A vulnerability's title"). Add an ADR amendment if the references field changes ADR 0129's model.
- Polaris reads and searches references, and says the standard when it records a vulnerability by hand.

## Done when
- The standard is written up.
- References show beside the title, in the Register (both views) and on the vulnerability, and search finds them.
- The source's title is kept and shown.
- Tasks 2–4 apply the standard to each source.