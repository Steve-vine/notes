---
id: 01M8XR8H5JHKVV64343QA3D6YE
created: 2026-12-03T10:47:33.810225Z
updated: 2026-12-03T11:00:55.081929Z
type: task
title: 'Open vulnerabilities follow their source''s current title, description, fix and CVSS unless a person edited them, once now and at every read after: VUL-208 reads "tar 6.2.1 has a known flaw" with "Upgrade tar 6.2.1 to 7.5.3"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2399
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent**; may need a one-off step after release. Found 3 Dec on production after v0.34.0. Follows COM-2386 and COM-2387. Companion: COM-2400 (fill description and CVSS from the Security Feed when the source gives none).

## What happens now
- On 2 Dec, while production was on v0.33, the Aikido feeds' Title setting was changed to name the package's flaw. Their 04:54 read on 3 Dec gave each Aikido **finding** a readable title. For example VUL-208's finding is now "tar 6.2.1 has a known flaw" (shown as Source's title).
- v0.33 didn't pass a finding's new title up to its vulnerability, so **VUL-208 still reads "CVE-2026-23745"**. So do VUL-67 "AIKIDO-2026-303617", VUL-177, VUL-224, VUL-65, GHSA-… and most of Chinwag V1's open vulnerabilities.
- v0.34 (COM-2386) lets a vulnerability follow only when **its finding's title changes during a read** and **the vulnerability's title still equals the finding's old title**, which is how it tells that nobody edited it. Neither is true for these any more: the finding's title won't change again, and "CVE-2026-23745" no longer matches it. So they're treated as if a person had retitled them, and they're stranded for good.
- **Description, fix (How to fix it) and CVSS score are copied from the source once, when a vulnerability is raised, and never again.** The Aikido feeds now send a fix ("Upgrade tar 6.2.1 to 7.5.3") and each finding has it, but VUL-208 and every vulnerability raised before shows no fix.

## What Steve wants
- Decide "a person edited this" per field from **what actually happened**: an edit by a person (on screen or through Polaris) to that field in the vulnerability's activity log. Not by comparing against the finding's previous value.
- **Title, description, fix and CVSS score (with its vector)** all follow the same rule. Severity already follows (unless a person set it) and is unchanged.
- **Once, after release:** every open or accepted vulnerability takes its source's current value for each field nobody has edited (the title tidied as COM-2387 does). Where it has findings from more than one source, use the one it was first raised from; for description, fix and CVSS, a source that gives none doesn't blank a value another source gave.
- **At every read after**, the same rule, so a mapping change, an upgrade or a missed read can never strand them again.
- A field a person edited, and Fixed, False positive and Logged-in-error vulnerabilities, keep theirs.
- Each change is recorded in the vulnerability's activity log as Compass's ("Title follows its source: was 'CVE-2026-23745'"; "How to fix it follows its source"). The CVE stays in references.

## Done when
- On production after release: VUL-208 reads "tar 6.2.1 has a known flaw" with How to fix it "Upgrade tar 6.2.1 to 7.5.3"; VUL-67 and the other AIKIDO-… ones read as their package's flaw with their fix; Chinwag V1's list reads like Chinwag V2's.
- A vulnerability whose title or fix someone edited keeps that field; its other fields still follow.
- A test covers: stranded title and fix follow; person-edited field stays; closed stays; a source with no description doesn't blank one; a later finding change still follows.