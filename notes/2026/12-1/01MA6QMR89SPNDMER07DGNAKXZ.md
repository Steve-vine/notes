---
id: 01MA6QMR89SPNDMER07DGNAKXZ
created: 2026-12-19T08:45:37.417359Z
updated: 2026-12-19T10:57:45.981245Z
type: task
title: 'What''s new: on a person''s first visit after a release, a window shows its version, date and changes, with one link to the full change log'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2635
sprint: sjwgmjf
blocked_by:
- 01MA6QM3KYEH9ZMQ7WFR2QK9F6
comments:
- id: 01MA6WDS8SCVJQAPX1XNP4AZ98
  author: Steve Vine
  at: 2026-12-19T10:09:11.960991Z
  text: |-
    Done: merged in PR #2627 (f836717f4), 19 Dec.
    - After a release, an internal person sees "What's new in Compass" once: each release they haven't seen, newest first, with its date and its New, Improved and Fixed lines. It has one link, "See the full change log", and a Close button.
    - Closing it (the button, the cross, Escape or a click outside) or following the link counts as seen. Compass remembers that for the person, so another browser doesn't bring it back.
    - A person added after the release, or a release with no lines, shows no window. When it is first switched on, existing people see only the running release.
    - Portal accounts never see it, and the API refuses them.
    - On staging it shows the build's lines since the last release. After you close it, only lines merged since then appear.
    - Browser smoke: sign-in marks every test account as seen, so the window covers no screen. A dedicated check shows it with a made-up release, checks the link, and checks that closing it is sent.
- id: 01MA6Z6PZX18QJEGDTY8XC5B5J
  author: Steve Vine
  at: 2026-12-19T10:57:45.981014Z
  text: |-
    Pre-UAT: Passed, with one thing for Steve to look at (staging staging-20261219-1032, 19 Dec ~11:00)
    - The browser smoke's sign-in marks every test account as seen, so none can bring up the real window. As E2E Viewer, in a browser the smoke never used, Compass reports nothing new and no window opens. That shows a close holds in another browser.
    - To see the window itself, I had the browser answer with this build's three real lines, as the smoke does. "What's new in Compass" showed the build name, 19 Dec 2026, the three New lines, "See the full change log" and Close.
      - Escape closed it and sent the mark (up to the build's newest line).
      - Following the link opened Overview ▸ Change log and the window closed.
    - E2E Asset Owner (portal only): what's new and mark seen are both refused, and no window shows in the portal.
    - Browser smoke green: 44 of 44 checks, including its own What's new check; 13 of 13 journeys.
    - Couldn't check with a real person: missing two releases, someone added after a release, and the window appearing by itself. The database tests cover these. **Steve: your own staging account hasn't seen it, so on your next visit it should open with this build's three New lines. Close it, then reload or use another browser, and it shouldn't come back.**
    Screenshots: ~/compass-uat/143/COM-2635/
assignee: steve
label:
- feature
priority: medium
task_status: review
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