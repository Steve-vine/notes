---
id: 01M91JWF348K745JQ1T9YENPDH
created: 2026-12-04T22:30:33.316634Z
updated: 2026-12-05T02:46:53.541775Z
type: task
title: One standard page bar, frozen at the bottom of the screen, first used on the Security feed
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2437
sprint: s5b5ggc
comments:
- id: 01M91MFBCMB920C1Z4KWVMNMVB
  author: Steve Vine
  at: 2026-12-04T22:58:20.692293Z
  text: |-
    Built and merged: PR #2436 (6d80583fa), 4 Dec 22:57 UTC. No migration, no API change.

    What people now see:
    - A list that pages has one bar at the bottom of the screen: the rows scroll, the bar stays put, just above the Polaris window when that's open.
    - It shows the count ("1–50 of 45,521", thousands separators; "0 of 0", or the list's own words, when nothing's found), "← Previous" and "Next →" (greyed at either end), compact page numbers (1 … 4 5 6 … 911) with the current one highlighted, and "Per page" 50 / 100 / 200 / 500, starting at 50.
    - The per-page choice is remembered for each person, per list; choosing a size goes back to page 1.
    - The page is kept in the address (link, refresh, Back land on the same rows). A filter, search or sort change goes back to page 1; moving page brings the rows back to the top.
    - One page only: just the count. Keyboard and screen-reader labels ("Previous page", "Next page", "Page 5", "Per page").
    - Security feed: the view switch, filters and column headers stay put, only the items scroll; the bar replaces the old page numbers and the "{total} items" count. "3 unread" stays in the filter row.
    - Screen conventions: a new "The page bar" entry; a sample on /dev/kit.

    Notes and choices:
    - **Steve to decide:** the per-page choice is kept in the person's browser (per person and list), so it doesn't follow them to another machine. Following the person, as pinned pages and chosen columns do, needs a small server change; it can be its own task if wanted.
    - The Security feed offers 50 / 100 / 200 (its server returns at most 200 at a time); 500 would be a one-line server change.
    - "Per page" stays visible on a single page when a smaller size would give more pages, so someone at 500 can get back to 50.
    - The older "Showing x of y / per page" control on other lists is left for COM-2441, which moves every list onto the bar.

    Pre-UAT on staging after deploy: the feed's bar stays fixed while items scroll (and above an open Polaris window); Previous, Next, a page number and Per page work; page in the address; a filter goes back to page 1; per-page remembered after reload.
- id: 01M921HTV5AZQYAA7B092PW272
  author: Steve Vine
  at: 2026-12-05T02:46:53.541547Z
  text: |-
    Pre-UAT on staging 1a762fd52 (5 Dec): **Passed.**
    Steps (E2E Admin A, E2E Test Company): Security feed: scrolled; Next, page numbers, last page, Per page, refresh; opened an item and Back; Exploit published, Unread only and Score sort from page 3; Polaris open; Everything view.
    Seen: "1–50 of 3,310", Previous greyed on page 1; the bar stays at the bottom while rows scroll, the head, filters and column header don't move. Next "51–100"; page 5 "201–250" survives a refresh; item → Back returns to the same rows. Last page "3,301–3,310 of 3,310", Next greyed. Per page 50/100/200; 100 → page 1, still 100 after reload. Exploit published "1–21 of 21"; filters and sort return to page 1. With Polaris open the bar sits just above it. Everything "1–50 of 126,364". "3,304 unread" stays in the filter row; the old "{total} items" is gone.
    Notes (not failures): paging replaces the browser history entry, so Back after paging leaves the feed rather than stepping a page; the Feed tab badge "3304" has no separator (as before).
    Screenshots: ~/compass-uat/sprint-136/COM-2437/feed-scrolled-bar.png, feed-bar-above-polaris.png
    Left: one feed item marked read.
assignee: steve
label:
- improvement
priority: high
task_status: review
---
**From Steve, 4 Dec.** The Vulnerabilities list is long enough to slow the screen, and Inventory won't be far behind. Steve wants paging like the Security feed's, but with the bar **frozen at the bottom of the screen**, and made the **standard page bar for every list**. This task builds the bar and puts it on the Security feed. The others (separate tasks) use it.

## Today
- **Security feed** (`securityFeed/feed/FeedTab.tsx:481-489`): Mantine `Pagination`, page numbers only, at the foot of the list; it scrolls away with the rows.
  - `PAGE = 50` is fixed. The page is in the URL as `offset`.
  - The count is "{total} items" in the FilterBar's right slot.
  - The page doesn't use `ScreenFrame`.
- **About a dozen lists page, each its own way:**
  - Prev/Next with "a–b of N" in `ScreenFrame.Footer`: Access Users, Groups, Devices, Directory roles and Shared mailboxes; Activity, Event log, Attestations compliance.
  - `PageSizeControl` ("Showing x of y", 50–500 per page) on some of them.
  - Mantine `Pagination` elsewhere.
- **The conventions already say it:** `brief/information-architecture.md` → "A register's head stays put — only the rows scroll" (:305-356): "the paging controls are fixed at the bottom"; "the paging footer freezes, and the count of what you are looking at goes with it".
- **Nothing else uses the bottom of the screen** except the Polaris window, and the shell already pads for it (`ShellFrame.tsx`, `--polaris-height`), so a `ScreenFrame.Footer` sits above Polaris.

## What people see
A bar frozen to the bottom of the list's screen: the rows scroll, the bar doesn't. It holds:
- **"1–50 of 45,521"**, with thousands separators. This is the list's count, so it isn't repeated above the rows. With nothing found: "0 of 0", or the list's own empty message.
- **"← Previous"** and **"Next →"**, worded exactly so (the screen-conventions test treats a bare "←" as a back link), disabled at either end.
- **Page numbers**, compact for many pages (1 … 4 5 6 … 911), for jumping.
- **"Per page": 50, 100, 200 or 500.** The default is 50. A person's choice is remembered for them, per list.
- **The page is kept in the address**, so a link, a refresh or the Back button lands on the same page. Changing a filter, search or sort goes back to page 1.
- With one page or fewer, the bar shows only the count.
- It works with the keyboard, and the buttons are labelled for screen readers.

**On the Security feed:** the feed uses the frame (its head and filters stay put, only the items scroll) and the new bar replaces its page numbers and the "{total} items" count. Its paging stays on the server, as now.

## Notes
- One shared component (e.g. `components/PageBar.tsx`) in `ScreenFrame.Footer`. It takes the total, the offset and page size from the URL (`useQueryNumber('offset')` pattern), and the page-size options.
  - The person's page size is kept with their preferences if that's how other per-person settings are kept (pinned pages follow the person, COM-1743); otherwise in the browser like `UsersPage`.
  - Fold `PageSizeControl` into it, or retire it once task "every list uses the standard page bar" lands.
- Update `brief/information-architecture.md` → Screen conventions with a short "The page bar" entry.
- Consider a screen-conventions test rule that a paged list uses the page bar.

## Done when
- On staging, the Security feed's bar stays fixed at the bottom while its items scroll, above the Polaris window when that's open.
- Previous, Next, a page number and per page all work. The page is in the address. A filter change returns to page 1.
- The per-page choice is remembered for the person.
- Vitest covers the bar: the counts and wording, the ends, page size, the URL.

Independent: frontend only, no migration, no API change.