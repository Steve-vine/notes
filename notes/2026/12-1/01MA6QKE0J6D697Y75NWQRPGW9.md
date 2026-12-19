---
id: 01MA6QKE0J6D697Y75NWQRPGW9
created: 2026-12-19T08:44:54.162805Z
updated: 2026-12-19T08:45:49.534195Z
type: task
title: 'ADR 0201: the Change log — where each change''s line comes from, how a release claims its lines, and the What''s new window'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2631
sprint: sjwgmjf
assignee: steve
label:
- brief
priority: medium
task_status: todo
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