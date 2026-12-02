---
id: 01M8WE7RTCKZ895SV1CFJQ9MKK
created: 2026-12-02T22:33:08.684061Z
updated: 2026-12-02T22:33:38.294585Z
type: task
title: 'Vulnerability titles (1 of 4): one naming standard — the title names the problem in sentence case, with no system, reference or full stop; references get their own field beside it; the source''s own title is kept'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2385
sprint: s5b5ggc
assignee: steve
label:
- feature
priority: medium
task_status: backlog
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