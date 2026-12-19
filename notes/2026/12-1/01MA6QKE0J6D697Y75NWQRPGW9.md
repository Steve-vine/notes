---
id: 01MA6QKE0J6D697Y75NWQRPGW9
created: 2026-12-19T08:44:54.162805Z
updated: 2026-12-19T08:58:59.757967Z
type: task
title: 'ADR 0201: the Change log — where each change''s line comes from, how a release claims its lines, and the What''s new window'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2631
sprint: sjwgmjf
comments:
- id: 01MA6RD7SDT50BZVRQN7MYGYJY
  author: Steve Vine
  at: 2026-12-19T08:58:59.757789Z
  text: |-
    Done: ADR 0201 merged to main in PR #2623 (19 Dec, 08:52). It changes docs only.

    What it decides, as agreed:
    - **Where it lives:** Overview ▸ Change log, open to every internal person. The menu-foot version links to it.
    - **Every PR carries its line** in changelog/changes/COM-NNNN.toml (its lines, or none = "why"). A required check fails a PR without one. Claude writes the lines; Steve reviews a release's lines before it is cut.
    - **Which release a line is in** is worked out from the tags when the image is built, so files never move. Lines no tag reaches yet are the running release's.
    - **The release's date** travels with its chart (releasedAt).
    - **What's new** shows once per person, remembered on the person. Someone who missed several releases sees them all. Existing people see the release that brings the change log once; a person created after a release sees nothing until the next.
    - **History** from v0.1.0 lives in changelog/releases/, with v0.1.0 summarised per feature.

    One thing settled on the way: on staging, a line seen in one staging build and released later can show once more, in the window after the release. Production never repeats a line.
assignee: steve
label:
- brief
priority: medium
task_status: review
---
Sprint 143 (Change log), planned with Steve 19 Dec 2026.

## Why
Compass has no record of what each release changed. Steve wants a Change log page and a one-time What's new window. A release copies the staging build and never rebuilds it, so a release's lines have to be in the build before the version is tagged. That, and who writes and reviews the lines, is a decision worth recording.

## What the ADR settles (agreed with Steve)
- **Where it lives:** a **Change log** page in the **Overview** section (not Admin), open to anyone who can open Overview, so every internal person. Portal accounts don't see it. The version number at the foot of the Compass menu links to it.
- **What it shows:** each release on one line (version and the day it was made), newest first, expanding to one line per change, each tagged **New**, **Improved** or **Fixed**.
- **Who writes the lines:** Claude writes each change's line when opening its PR. A change nobody would notice (CI, internals, performance with no visible effect) says so and has no line. **Steve reviews a release's lines before it is cut**, and Claude prompts him for that review whenever he asks for a release.
- **How a release claims its lines:** lines wait with the work on main. A release takes every waiting line and files it under its version and date.
- **The window:** on a person's first visit after a new release they see the version, date and lines, with one link, *See the full change log*. They see it once, remembered per person on the server so it follows them to any browser. Someone who missed several releases sees them all in one window, newest first. A new person doesn't get one on their first sign-in. Main app only (not the Vendor Portal, Trust Centre or staff portal).
- **Staging:** each staging deploy counts as a release named after its build, so the window and page can be tested before production. Production shows release numbers.
- **History:** filled in from v0.1.0. v0.1.0 (everything up to Sept 2026, ~650 changes) is summarised as one line per feature that shipped, not one per change.

## Done when
- [ ] decisions/0201-change-log.md is accepted and covers each point above.
- [ ] It says how the running release knows its own date and lines when its build predates the tag.

## Notes
- **Independent** (docs only).
- Facts: production's APP_VERSION is the release number (chart appVersion) and staging's is its staging-* tag. GET /api/v1/meta serves it and the menu foot shows it already. Per-person preferences live on the user (PATCH /auth/me/preferences, like pinned pages, COM-1743).