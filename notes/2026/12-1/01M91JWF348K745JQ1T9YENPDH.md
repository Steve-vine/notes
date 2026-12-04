---
id: 01M91JWF348K745JQ1T9YENPDH
created: 2026-12-04T22:30:33.316634Z
updated: 2026-12-04T22:31:56.220178Z
type: task
title: One standard page bar, frozen at the bottom of the screen, first used on the Security feed
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2437
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: high
task_status: active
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