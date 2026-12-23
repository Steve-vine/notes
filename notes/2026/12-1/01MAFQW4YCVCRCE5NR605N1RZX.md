---
id: 01MAFQW4YCVCRCE5NR605N1RZX
created: 2026-12-22T20:42:49.676024Z
updated: 2026-12-23T10:03:39.658346Z
type: task
title: The "Raise inferred findings" preview times out on a real-sized company (about 7 minutes, then "Couldn't work out what it would raise") and leaves the API answering errors to other pages
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2696
sprint: shmmcvn
comments:
- id: 01MAH5PGRA81RPHASWX7ZPA4MF
  author: Steve Vine
  at: 2026-12-23T10:03:39.658172Z
  text: |-
    Merged in PR #2686 (3b575cf50). Not deployed yet.

    What changes: switch on "Raise inferred findings" and the preview is now worked out in the background. While it works it says how far it has got ("500 of 11,024 advisories judged…"). The answer says when it was worked out and has a "Work it out again" button, and if you come back within ten minutes you see the same answer. If it can't finish, it says why, offers Try again, and nothing else on Compass is affected. The website never works it out itself any more, so other pages can't be slowed by it.

    Timing, on a copy built to Test Company's size (1,263 laptops, about 1,500 titles, about 22,000 advisories): before, 65 seconds, peaking at 1.9 GB of memory (on staging it took about 7 minutes because the page asked up to four times). After, 11 seconds at 0.7 GB. Run against the same data, the old and new figures came out identical, products and advisories included.

    Why it was slow: it judged every advisory separately on every laptop, about 750,000 times, when nearly all laptops share a handful of versions. Now it judges each advisory once per version.

    Worth knowing before switching it on: at Test Company's size it would raise about 1.56 million findings. About 1.1 million of those are Possible, because no Microsoft 365 Apps version can be compared. Raising already happens in the background and is faster now, but that number is the thing to look at on staging first.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found switching sprint 144 on in staging's **Test Company** (production's feeds; 1,263 devices) on 22 Dec, staging ee8cc745f.

**What happens**
- Vulnerabilities ▸ Settings ▸ switch "Raise inferred findings" on (not saved). The preview spins for about 7 minutes, then reads "Couldn't work out what it would raise".
- Straight after, other pages on staging briefly answered errors. The preview's request appears to tie up the API.
- In E2E Test Company (33 machines) the same preview answers in seconds. Production is Test Company's size, so this would happen there. Until it's fixed, nobody can see what switching inference on would do, and the release's main decision can't be made.

**Done when**
- On Test Company the preview answers within about 30 seconds, or works in the background with progress and the result kept, never holding an API process for minutes.
- A preview that can't finish says so plainly and doesn't affect other pages.
- Its figures are the same as before (COM-2689 and COM-2693's breakdown, adding up).
- Tested at Test Company's size (about 1,300 devices, their installed software and the full Security Feed), with the time recorded in the PR.