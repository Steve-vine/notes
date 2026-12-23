---
id: 01MAFQW4YCVCRCE5NR605N1RZX
created: 2026-12-22T20:42:49.676024Z
updated: 2026-12-23T10:38:00.519299Z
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
- id: 01MAH7NDA76510WEXFY10YGMZR
  author: Steve Vine
  at: 2026-12-23T10:38:00.519147Z
  text: |-
    Last pre-UAT check, 23 Dec (staging 3b575cf50), as E2E Admin A: Passed.

    Test Company (looked at only, nothing saved):
    - Vulnerabilities ▸ Settings. Switched on "Raise vulnerabilities inferred from installed software" without pressing Save.
    - Progress showed straight away: "Waiting for the worker…", then "Working out what it would raise: 0 of 13,968 advisories judged…", counting up in steps of 500–1,000. It reached 13,968 of 13,968 at 31 s, and the figures appeared at 43 s.
    - "Saved now, it would raise 1,575,963 Confirmed vulnerabilities, 2,146 Known exploited and 1,136,861 Possible ones to confirm, across 1,209 machines (one per CVE per machine), and 0 Out of support, no fix." Under it: "470 Confirmed findings have no fix yet, so they aren't raised."
    - Where it comes from:
      - Microsoft · Edge on 1,179 machines (at 159.0.4402.72, 159.0.4402.55, 158.0.4370.61): 1,138,106 Confirmed, 1,374 Known exploited, 113,885 Possible
      - Google · Chrome on 462 machines: 395,308 Confirmed, 492 Known exploited
      - Apple · macOS on 39 machines: 22,866 Confirmed, 119 Known exploited, 12,522 Possible
      - Microsoft 365 Apps on 1,143 machines: 10,675 Confirmed, 969,264 Possible
      - .NET (Runtime) on 1,154 machines: 8,752 Confirmed, 160 Known exploited, 27,814 Possible
      - Other products: 256 Confirmed, 1 Known exploited, 13,376 Possible
      The products add up exactly to the three totals.
    - Advisories on the most machines: CVE-2026-14037, -14043, -14044, -14055 and -14056 (Chrome, Edge), each Confirmed on 1,179 machines.
    - While the preview was working I opened Inventory (6.4 s), Vulnerabilities ▸ Register (3.8 s) and Risks (0.9 s) in a second tab. All loaded normally, with no errors.
    - "Work it out again" showed "Waiting for the worker…" and the progress again, then the same figures at 46 s, stamped "Worked out 23 Dec 2026, 10:32".
    - I switched it off (Save stayed greyed out), left the page and reloaded: the switch reads off.

    E2E Test Company:
    - The same steps took 8 s (12,650 advisories). It showed 136,180 Confirmed, 459 Known exploited and 21,705 Possible across 33 machines.
    - Known exploited and Possible match what we saw before. Confirmed is 10 higher than the 136,170 seen on 22 Dec, and all 10 are on the one Edge machine (554 now, 544 then). The product lines otherwise match. That fits new Chromium advisories arriving in the Security Feed overnight, not a change from this task.
    - Switched off, reloaded: reads off. The account was left on E2E Test Company, which still reads that after a reload.

    Worth knowing before deciding on inference (logged as a new task): about 72% of Test Company's Confirmed, 1.14 million, is Edge. CVE-2026-14037 is a Chrome fix from June (fixed in Chrome 150.0.7871.47). Microsoft lists Edge without any versions, yet it is counted Confirmed on every Edge machine at 158–159.

    Screenshots: ~/compass-uat/sprint-144/COM-2696/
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