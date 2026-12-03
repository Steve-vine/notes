---
id: 01M8XRX7ZTN4K120QYZPG5QEM1
created: 2026-12-03T10:58:52.538241Z
updated: 2026-12-03T16:20:39.535774Z
type: task
title: 'A vulnerability with a CVE whose source gave no description or CVSS score takes them from the Security Feed (NVD), shown as NVD''s: VUL-208 gets node-tar''s description and CVSS 6.1'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2400
sprint: s5b5ggc
comments:
- id: 01M8XXCZCWKHRFMV9TYPD61WK7
  author: Steve Vine
  at: 2026-12-03T12:17:22.332667Z
  text: |-
    Built: PR #2409, merged to main 3 Dec 12:16. Migration 1001 records which values a vulnerability took from the Security Feed. Builds on COM-2399.

    What you'll see:
    - A vulnerability whose sources gave no description takes the Security Feed's summary for its CVE (or an advisory the feed holds, such as a GHSA). Likewise its CVSS score and vector when no source gave one: NVD's first, otherwise a vendor's.
    - Under the description and score: "NVD's description, from the Security Feed: CVE-2026-23745. No source gave one." The CVE opens the Security Feed item (plain text in the User Portal).
    - Several CVEs: it takes the highest-scoring one's and adds "It also names CVE-…, CVE-…", each linked.
    - Severity and fix-by stay the source's. Where NVD's score falls in another band, both show side by side in the header and on the Fix card ("High  NVD 6.1 Medium"). Under the score: "NVD's score is Medium. Its severity stays High, as its source gave it, and so does its fix-by date."
    - When a source starts giving its own description or score, that replaces the feed's at the next read. A person's edit is never replaced, even when they emptied the field.
    - It fills when a vulnerability is raised, at every source read, when the Security Feed learns of or rescores the CVE, and nightly at 00:25 UTC. The first night after release fills every open or accepted vulnerability raised before.
    - The timeline notes it as Compass's: "Description from the Security Feed (NVD, CVE-…)", "CVSS 6.1 from the Security Feed (NVD, CVE-…)".
    - A scanner's own issue with no CVE (AIKIDO-2026-…) stays empty. One whose scanner described and scored it (Nessus) is unchanged. Hand-recorded and closed vulnerabilities are left alone.
    - Polaris says where a vulnerability's description and CVSS came from, and that the severity stays the source's when the bands differ.

    Decisions:
    - "NVD (all published CVEs)" shows as "NVD".
    - Only references shaped like advisory IDs (GHSA-…, RHSA-…) are looked up. Rejected CVEs give nothing.
    - A summary NVD rewords reaches vulnerabilities at the nightly catch-up. New items and rescores arrive right after the feed read.
    - The "from NVD" marking is on the vulnerability page. The register list shows the score beside the severity as before.
    - ADR 0129 has a dated Amended block.

    Tested: 9 new integration tests (filled later and when raised; NVD with the Medium band; severity, fix-by and owner unchanged; an NVD rescore followed; a source's value wins; a scanner's own left alone; a person's edit or cleared score kept; no CVE stays empty; several CVEs; a GHSA by reference; closed left alone), a Polaris test, and screen tests for the marking, link and side-by-side band. CI was green.

    To check: in production after release and the first night, VUL-208 shows node-tar's description and CVSS 6.1 marked NVD, still High, with the same owner and due date.
- id: 01M8YBAEFF74M7SFQCG1P3KQEV
  author: Steve Vine
  at: 2026-12-03T16:20:39.535538Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed**

    Steps, as E2E Admin A:
    1. Imported a Nessus finding with CVE-2023-48795 and no description or CVSS (VUL-130).
    2. Opened VUL-130.
    3. Opened VUL-120, where Nessus gave a description but no CVSS (CVE-2024-3094).
    4. For contrast, opened VUL-1 (raised from a feed item) and VUL-45 (Version match).

    Seen:
    - **VUL-130:**
      - Description: "Palo Alto Networks's description, from the Security Feed: CVE-2023-48795. No source gave one", with a link to the feed item.
      - CVSS 6.0, "Palo Alto Networks's score, from the Security Feed".
      - "Palo Alto Networks's score is Medium. Its severity stays High, as its source gave it, and so does its fix-by date."
      - The timeline records both ("Description from the Security Feed (Palo Alto Networks, CVE-2023-48795)" and "CVSS 6 from the Security Feed").
    - **VUL-120** kept Nessus's own description and gained "NVD's score, from the Security Feed": CRITICAL NVD 10.0, with fix-by unchanged.
    - VUL-1 and VUL-45 are unchanged.

    Note: for CVE-2023-48795, staging's feed item is a Palo Alto advisory, so the vendor's value was used. That fits "NVD's first, else a vendor's" only if staging's feed has no NVD entry for that CVE.

    Clean-up: VUL-130 closed as False positive (pre-UAT data).

    Screenshots: ~/compass-uat/sprint-136/COM-2400/ (vul-130-from-the-feed, vul-120-cvss-from-feed).
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent.** Found 3 Dec on production. Companion to COM-2399 (details follow their source).

## What happens now
- Aikido's issue export carries **no description and no CVSS score**: every record in a preview of "Issues in containers" has both empty. Hundreds of open vulnerabilities (Chinwag V1, Chinwag V2…) open with an empty description and no score, so a person can't tell what the flaw is without leaving Compass.
- The **Security Feed already holds them**. For CVE-2026-23745 (VUL-208) it has NVD's description ("node-tar … fails to sanitize the linkpath of Link and SymbolicLink entries … fixed in 7.5.3"), CVSS 6.1 with its vector, the fixed version and links to the patch and advisory. The vulnerability doesn't use any of it.

## What Steve wants
- When a vulnerability names a CVE (or an advisory the Security Feed holds, such as a GHSA) and **no source gave a description**, its description is the Security Feed's summary for it. Likewise the **CVSS score and vector** when no source gave one (NVD's score first, else the vendor's).
- Each is clearly shown as **from NVD** (or whichever feed source), not as the scanner's, with a link to the Security Feed item.
- A **source's own** description or score always wins, and replaces the Security Feed's as soon as one arrives. A value a **person** edited is never replaced.
- **Severity stays the source's.** Where the Security Feed's score implies a different band (VUL-208: Aikido says High, NVD 6.1 is Medium), both are shown side by side; Compass doesn't change the severity or the fix-by date.
- A vulnerability with several CVEs takes the highest-scoring one's, and lists the others.
- It applies to existing open and accepted vulnerabilities once after release, and to new ones as they're raised. If the Security Feed learns of a CVE later, a vulnerability still missing its description or score picks it up then.
- Aikido's own AIKIDO-2026-… issues have no CVE and stay without a description or score; that's expected.

## Done when
- On production after release: VUL-208 shows NVD's description of the node-tar flaw and CVSS 6.1 (marked NVD), still High, still owned and due as before.
- A vulnerability whose scanner gave a description or score (a Nessus one) is unchanged.
- A test covers: filled from the Security Feed; source value wins; person-edited value kept; no CVE stays empty; severity unchanged.