---
id: 01M8WE844R79MRTSCFVAAYRZ6Q
created: 2026-12-02T22:33:20.28013Z
updated: 2026-12-02T22:33:41.300651Z
type: task
title: 'Vulnerability titles (2 of 4): titles Compass writes itself follow the standard — server agent and custom checks drop the "(CHB-13)" suffix, version-match and Security Feed titles name the product''s flaw, and the cloud and Collection fallbacks read as problems'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2386
sprint: s5b5ggc
blocked_by:
- 01M8WE7RTCKZ895SV1CFJQ9MKK
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**Stacked on COM-2385** (the standard and the references field). The Compass checks source is COM-2373, which follows the same standard.

## What changes
- **Server agent built-in checks:** "System drive isn't encrypted (CHB-13)" → **"System drive isn't encrypted"**, with CHB-13 in references. The same for every CHB check.
- **Custom server checks:** "SentinelOne isn't installed or running (CHC-188)" → the same without the suffix, with CHC-188 in references.
- **Version match and Security Feed:** where the title today is the advisory's title or a bare CVE, it names the product's flaw: **"OpenSSL 3.0.2 has a known flaw"**, or the advisory's own headline tidied (task 3's rules), with the CVEs in references.
- **GCP:** "Os vulnerability: CVE-…" → the finding's category as a problem (e.g. "OS package has a known flaw"), with the CVE in references.
- **Collection feed fallbacks** (configuration, not code, ADR 0147):
  - The wording an integration's feed settings use when the service sends no title (e.g. Aikido's "A vulnerable package in the image …") is reworded to the standard in the shipped and live definitions.
  - The feed-settings help says the standard.
- Open vulnerabilities take the new title at their next read, unless a person edited it. Closed ones keep theirs.

## Done when
- In E2E Test Company:
  - server-agent and custom-check vulnerabilities read as problems with no suffix, and their check refs show in references and are searchable;
  - version-match vulnerabilities name the product's flaw.
- A hand-edited title is untouched.