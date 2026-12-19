---
id: 01MA6QMR89SPNDMER07DGNAKXZ
created: 2026-12-19T08:45:37.417359Z
updated: 2026-12-19T09:32:45.766842Z
type: task
title: 'What''s new: on a person''s first visit after a release, a window shows its version, date and changes, with one link to the full change log'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2635
sprint: sjwgmjf
blocked_by:
- 01MA6QM3KYEH9ZMQ7WFR2QK9F6
assignee: steve
label:
- feature
priority: medium
task_status: active
---
Sprint 143 (Change log). Follows ADR 0201 (COM-2631) and the page (COM-2633).

## Why
People should find out what changed without having to go looking.

## What people see
- The first time an internal person opens Compass after a new release, a **What's new** window shows the release's **version**, **date** and its lines (New / Improved / Fixed), with one link: **See the full change log** (Overview ▸ Change log).
- Closing it, or following the link, means they won't see it again for that release, in any browser (remembered per person on the server).
- If they missed several releases, the window shows them all, newest first, in one window.
- A new person doesn't get it on their first sign-in. It starts from the next release.
- A release with no lines shows no window.
- It isn't shown in the Vendor Portal, Trust Centre or staff portal.
- On staging it appears after each staging deploy that brings new lines, so it can be tested.

## Done when
- [ ] After a release, an internal person sees the window once. Closing it, or reloading in another browser, doesn't bring it back.
- [ ] Someone who missed two releases sees both, newest first.
- [ ] A brand-new person sees no window. A release with no lines shows none.
- [ ] The link opens Overview ▸ Change log and counts as seen.
- [ ] Portal accounts never see it.
- [ ] The Browser smoke (every screen, every test account) isn't blocked by the window. It closes it, or the test accounts start up to date. Browser smoke checks the window once.

## Notes
- **On the chain** (migration: the last release each person has seen; API to read what's new and mark it seen). It could sit beside the other preferences on the user (PATCH /auth/me/preferences).
- No one-time window exists yet (RestoredCompanyNotice.tsx and TravelNote.tsx only remember in localStorage).