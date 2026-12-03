---
id: 01M8WE844R79MRTSCFVAAYRZ6Q
created: 2026-12-02T22:33:20.28013Z
updated: 2026-12-03T01:28:23.079866Z
type: task
title: 'Vulnerability titles (2 of 4): titles Compass writes itself follow the standard — server agent and custom checks drop the "(CHB-13)" suffix, version-match and Security Feed titles name the product''s flaw, and the cloud and Collection fallbacks read as problems'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2386
sprint: s5b5ggc
blocked_by:
- 01M8WE7RTCKZ895SV1CFJQ9MKK
comments:
- id: 01M8WR8KX5Z00TH7DMW5PEJCCV
  author: Steve Vine
  at: 2026-12-03T01:28:22.181802Z
  text: |-
    Merged to main, 3 Dec 01:27 GMT: PR #2398, 5e00c2416. No migration or API change.
    What you now see:
    - Server checks read as the problem alone, with no "(CHB-13)" on the end. E.g. "System drive isn't encrypted" has CHB-13 in its references, so searching CHB-13 still finds it. Custom checks work the same way ("SentinelOne isn't installed or running", CHC-188 in references), and always start with a capital.
    - Version match names the product's flaw, the same on every server running it: e.g. "Windows Server 2022 has a known flaw", "The openssl 3.0.2 package has a known flaw". The CVE is in references, and the advisory's headline shows as "Source's title".
    - A Security Feed match raised by a person names what that system runs ("PHP 8.2.20 has a known flaw"). Otherwise it uses the advisory's headline without a leading "CVE-…:" or trailing full stop. Failing both, it reads "Software has a known flaw".
    - Google Cloud names the package's flaw ("The openssh 9.6 package has a known flaw"), or the category's ("OS package has a known flaw"), instead of "Os vulnerability: CVE-…".
    - A Collection feed's Title setting has help that states the standard, including what to write when the service sends no title. Polaris gets the same text.
    - Open and Accepted vulnerabilities take the new title at their next read, unless someone edited the title. Fixed, False positive and Logged in error keep the title they closed with.
    Worth checking:
    - Earlier Security Feed raises keep their old titles, because a raise is never re-read.
    - Version match always names the product rather than the advisory's headline; the headline is kept as Source's title.
    - An open feed vulnerability now also follows if the outside service rewords its own title.
assignee: steve
label:
- improvement
priority: medium
task_status: review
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