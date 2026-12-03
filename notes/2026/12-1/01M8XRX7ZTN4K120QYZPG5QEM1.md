---
id: 01M8XRX7ZTN4K120QYZPG5QEM1
created: 2026-12-03T10:58:52.538241Z
updated: 2026-12-03T10:58:56.241815Z
type: task
title: 'A vulnerability with a CVE whose source gave no description or CVSS score takes them from the Security Feed (NVD), shown as NVD''s: VUL-208 gets node-tar''s description and CVSS 6.1'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2400
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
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