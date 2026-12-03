---
id: 01M8XR8H5JHKVV64343QA3D6YE
created: 2026-12-03T10:47:33.810225Z
updated: 2026-12-03T10:47:36.225129Z
type: task
title: 'Open vulnerabilities whose title nobody edited take their source''s current title, once now and at every read after: VUL-208 reads "tar 6.2.1 has a known flaw", not "CVE-2026-23745"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2399
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Independent**; may need a one-off step after release. Found 3 Dec on production after v0.34.0. Follows COM-2386 and COM-2387.

## What happens now
- On 2 Dec, while production was on v0.33, the Aikido feeds' Title setting was changed to name the package's flaw. Their 04:54 read on 3 Dec gave each Aikido **finding** a readable title. For example VUL-208's finding is now "tar 6.2.1 has a known flaw" (shown as Source's title).
- v0.33 didn't pass a finding's new title up to its vulnerability, so **VUL-208 still reads "CVE-2026-23745"**. So do VUL-67 "AIKIDO-2026-303617", VUL-177, VUL-224, VUL-65, GHSA-… and most of Chinwag V1's open vulnerabilities.
- v0.34 (COM-2386) lets a vulnerability follow only when **its finding's title changes during a read** and **the vulnerability's title still equals the finding's old title**, which is how it tells that nobody edited it. Neither is true for these any more: the finding's title won't change again, and "CVE-2026-23745" no longer matches it. So they're treated as if a person had retitled them, and they're stranded for good.

## What Steve wants
- Decide "a person edited this title" from **what actually happened**: a title edit by a person (on screen or through Polaris) in the vulnerability's activity log. Not by comparing against the finding's previous title.
- **Once, after release:** every open or accepted vulnerability whose title nobody has edited takes its source's current title (the finding's title, tidied as COM-2387 does). Where it has findings from more than one source, use the one it was first raised from.
- **At every read after**, the same rule, so a mapping change, an upgrade or a missed read can never strand titles again.
- A hand-edited title, and Fixed, False positive and Logged-in-error vulnerabilities, keep theirs.
- The retitle is recorded in each vulnerability's activity log as Compass's ("Title follows its source: was 'CVE-2026-23745'"). The CVE stays in references.

## Done when
- On production after release: VUL-208 reads "tar 6.2.1 has a known flaw", VUL-67 and the other AIKIDO-… ones read as their package's flaw, and Chinwag V1's list reads like Chinwag V2's.
- A vulnerability whose title someone edited is untouched.
- A test covers: stranded title follows; person-edited title stays; closed stays; and a later finding retitle still follows.