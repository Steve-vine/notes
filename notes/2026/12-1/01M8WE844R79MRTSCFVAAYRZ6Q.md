---
id: 01M8WE844R79MRTSCFVAAYRZ6Q
created: 2026-12-02T22:33:20.28013Z
updated: 2026-12-03T04:46:29.363582Z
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
- id: 01M8X3KCFK307CN2Z5R2BBTK0W
  author: Steve Vine
  at: 2026-12-03T04:46:29.363371Z
  text: |-
    Pre-UAT: **Passed**, except custom checks: **Couldn't check**. Staging 86be8f538, E2E Test Company, as E2E Admin A. The company's agent servers (mpwxautomate, srv-rig-rocky, srv-rig-ubuntu) report for real; I didn't fake anything.

    - **Server-agent vulnerabilities read as problems, with no suffix:** passed. The open ones read:
      - "System drive isn't encrypted" (CHB-13), VUL-81;
      - "TLS 1.0 or TLS 1.1 is on" (CHB-22);
      - "IP forwarding is on" (CHB-34);
      - "Neither SELinux nor AppArmor is enforcing" (CHB-31);
      - "Administrators include accounts not on the allowed list" (CHB-17).

      Each shows its check in references, and searching "CHB-13" finds VUL-81 alone. VUL-87, which is fixed, keeps "srv-rig-ubuntu: IP forwarding is on (IPv4)" as closed ones should. (01-vul81-server-check.png)
    - **A hand-edited title is untouched:** passed. I changed VUL-83's title to "COM-2386 pre-UAT hand-edited: SELinux and AppArmor are both off". Then I pressed Read now on srv-rig-rocky (AST-70), the button on its page. The agent re-read at 04:45: the title stayed as I wrote it, with "Source's title: Neither SELinux nor AppArmor is enforcing" under it. (04-read-now.png, 05-vul83-hand-edit-kept.png)
    - **Version-match vulnerabilities name the product's flaw:** passed. Examples:
      - "The libxml2 2.9.14+dfsg package has a known flaw";
      - "The curl-minimal, libcurl-minimal 7.76.1 package has a known flaw";
      - "The libmodulemd 2.13.0 package has a known flaw".

      The CVE is in references and the advisory's headline is the Source's title, for example VUL-104 "Source's title: A flaw was found in libmodulemd". They were re-read at 03:41 and 04:41. (06, 07)
    - **Custom checks lose "(CHC-…)":** Couldn't check. E2E's only custom-check vulnerability, VUL-89, still reads "E2E pre-UAT 133: the cron service isn't running (CHC-28)". CHC-28 has been switched off for E2E Test Company since 30 Nov (its comments say so), so the check hasn't been read since this build. That's expected behaviour, not a fault; I left the setting alone. Steve: look at a custom-check vulnerability on a server whose check is on, for example CHC-188 on production after release, or switch CHC-28 back on for E2E and press Read now on srv-rig-ubuntu. (02-vul89-custom-check-not-read.png)
    - **Security Feed, Google Cloud, and Collection feed help:** not in "Done when", and not checked.

    For Steve to judge, not failures:
    1. Version match keeps one vulnerability per CVE, so a server now shows many rows with the same title, told apart only by the CVE beside it. srv-rig-ubuntu has about 20 rows of "The libxml2 2.9.14+dfsg package has a known flaw", and Group by issue doesn't merge them, because each CVE is its own issue.
    2. Where the advisory had no headline, Source's title is the bare CVE again, for example VUL-99 "Source's title: CVE-2025-5222".
    3. "The python3, python3-libs 3.9.25 package has a known flaw" reads a little awkwardly where two packages share a version.

    Screenshots: ~/compass-uat/sprint-136/COM-2386/.

    Test data left:
    - VUL-83's title is now hand-edited ("COM-2386 pre-UAT hand-edited: …"), so it won't follow future wording changes;
    - one Read now on srv-rig-rocky, recorded in its History.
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