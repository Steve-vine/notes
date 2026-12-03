---
id: 01M8XR8H5JHKVV64343QA3D6YE
created: 2026-12-03T10:47:33.810225Z
updated: 2026-12-03T16:20:34.592468Z
type: task
title: 'Open vulnerabilities follow their source''s current title, description, fix and CVSS unless a person edited them, once now and at every read after: VUL-208 reads "tar 6.2.1 has a known flaw" with "Upgrade tar 6.2.1 to 7.5.3"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2399
sprint: s5b5ggc
comments:
- id: 01M8XVGBSMT4KDEKXMS4JMPRZ4
  author: Steve Vine
  at: 2026-12-03T11:44:16.180187Z
  text: |-
    Built: PR #2407, merged to main 3 Dec 11:42 (6430ae3d5). No migration.

    What you'll see:
    - An open or accepted vulnerability a source brought in takes the source's current title, description, how to fix it and CVSS score (with its vector), at every read of any source and again each night.
    - VUL-208 and the other titles stranded under v0.33 follow their finding: "tar 6.2.1 has a known flaw", with "Upgrade tar 6.2.1 to 7.5.3". Vulnerabilities raised before a source started sending a fix now get it.
    - A field a person edited (on screen or through Polaris) keeps the person's value. This is judged field by field from the vulnerability's activity log, so its other fields still follow.
    - Fixed, False positive and Logged in error keep what they closed with. A vulnerability recorded by hand keeps the person's words.
    - Several sources: the title comes from the source it was first raised from. Description, fix and CVSS come from that source when it gives one, otherwise from another. A source that gives none never blanks another's value.
    - The timeline shows each change as Compass's: "Title follows its source: was 'CVE-2026-23745'", "Description follows its source", "How to fix it follows its source", "CVSS follows its source: was 7.5". The CVE stays in references. Severity is as before.
    - A Compass follow-up that happens while a person does something else (placing a target, say) is never logged as that person's edit.

    Timing after release: the Aikido feeds fix their vulnerabilities at their next read. Everything else (Nessus uploads that may never come again, targets no longer reported) is brought into line by a new nightly job at 00:25 UTC, "Bringing open vulnerabilities into line with what their sources say now".

    For you to decide:
    - The timeline says "How to fix it" (your words), but the vulnerability page labels that field "Recommendation". Should they match?
    - Saving the edit form sends every field. If the CVSS vector works out to a different score than the source gave, saving it counts as a person's CVSS edit, and CVSS stops following.

    Also: the earlier title-following rule (COM-2386, only when the old title still matched) is replaced by this one. ADR 0129 has a dated Amended block.

    Tested: a new test file covers a stranded title and fix following, a person-edited field staying, a closed one staying, a source with no description not blanking one, and a later finding change still following. The unit suite and about 45 vulnerability, feed, cloud and server-agent integration files pass. CI was green.

    To check: on staging after the deploy, that an edited title or fix stays put after a feed run while the other fields follow. In production after release: VUL-208, VUL-67 and Chinwag V1's list.
- id: 01M8YBA9N0ZT0YZFTMET522VY3
  author: Steve Vine
  at: 2026-12-03T16:20:34.592233Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed**

    Steps, as E2E Admin A:
    1. Imported a made-up Nessus file onto a test app server. It raised VUL-129 "COM-2399 pre-UAT follow test v1".
    2. Details ▸ Edit: changed its Recommendation and saved.
    3. Imported a second read of the same finding, with a new title, description, recommendation and CVSS.

    Seen:
    - History after the edit: "Recommendation: COM-2399 fix v1. → COM-2399 fix edited by a person." by E2E Admin A. Only that field changed.
    - After the second read:
      - The title, description and CVSS (6.5, with its new vector) followed the source.
      - The Recommendation stayed as the person wrote it.
      - The timeline reads "Title follows its source: was '…v1'", "CVSS follows its source: was 5.3" and "Description follows its source".
    - VUL-117's earlier hand-edited title was also kept.

    Clean-up: VUL-129 closed as False positive (pre-UAT data).

    Screenshots: ~/compass-uat/sprint-136/COM-2399/ (vul-129-after-person-edit, vul-129-history-person-edit, vul-129-after-second-read, vul-129-timeline-after-second-read).
assignee: steve
label:
- bug
priority: medium
task_status: review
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