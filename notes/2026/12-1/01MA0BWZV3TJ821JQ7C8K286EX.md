---
id: 01MA0BWZV3TJ821JQ7C8K286EX
created: 2026-12-16T21:24:57.827171Z
updated: 2026-12-17T03:02:11.983237Z
type: task
title: A server Compass can't yet check for missing fixes says so plainly everywhere (not "no patches"), and the Linux fixes source finishes catching up on a new release within the hour, not every two hours
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2588
sprint: szastez
comments:
- id: 01MA0TZTK26SXWD7RYWSCEWJG3
  author: Steve Vine
  at: 2026-12-17T01:48:39.394703Z
  text: |-
    Done — merged in PR #2579 (1c3af202f).

    A server Compass can't check yet now says so, everywhere its patch level shows:
    - A grey "Not checked yet" pill in place of Behind / Up to date, with the reason in plain words: its release's fixes are still being read, the Linux distributions source is switched off, Compass doesn't hold fixes for that release, or nothing reports its installed software (e.g. Azure without Change Tracking). It is never shown as Up to date or "no fixes missing"; its last update reads "Last updated 〈date〉".
    - Shown on: the server's patch level, the company's Server agent card (reason on hover), each machine's Patching line in Overview ▸ Instances, and the Patching tab.
    - While a release's fixes are being read, the reason says how far it has got and roughly when it'll finish: "(about 2,100 of 4,800 read; done by about 23:40)".
    - The Patching tab has a "Not checked yet" view with a count, listing each such machine and why. It is separate from Overdue and from "Waiting for a fix".
    - The asset's Overview Patching line counts them apart: "… · 7 servers checked · 2 not checked yet".
    - Polaris names every server it couldn't check, with why, alongside those it checked; asked about one such server it says "not checked yet, because…", never 0 fixes.
    - Catching up: while the Linux distributions source still has advisories left for a new release, it reads again at each 10-minute check instead of waiting two hours, then goes back to its normal interval; when it finishes, every server is checked again. Security Feed ▸ Sources shows "Catching up: X of Y advisories read".

    For pre-UAT (once on staging): a server on a release the Linux source hasn't finished reading (or an Azure machine with no software reported) shows Not checked yet with its reason on its Patching tab and in Overview; the Patching tab's Not checked yet view lists it; Security Feed ▸ Sources shows Catching up while reading; Polaris's missing-fixes answer names it.
- id: 01MA0Z6FRFF1KVSXS47E6N33V3
  author: Steve Vine
  at: 2026-12-17T03:02:11.983007Z
  text: |-
    Pre-UAT (staging fffb4e7a8, 17 Dec, E2E Test Company, E2E Admin A): **Passed for what E2E can show; Couldn't check the "Not checked yet" pill itself**.

    - **Polaris** (staging's missing-fixes tool) answers "servers_checked 3, servers_not_checked_yet []" for E2E Test Company, so it names who is and isn't checked. All 3 E2E servers have a package list and a read distribution, so none are waiting. ✔
    - **Security Feed ▸ Sources:** "Linux distributions (OSV.dev)" was last read 17 Dec 02:43. It's caught up, so there's rightly no "Catching up" line. ✔
    - **Found:** the Inventory Overview line "Not checked yet: 10 machines" was counting 10 workstations with no patch list, not servers. COM-2592 fixes forward so servers and devices are named apart.
    - **Couldn't check:** the grey "Not checked yet" pill with its reason on the patch level, the Server agent card, the instance panels and the Patching tab's "Not checked yet" view. It needs a server on a release OSV is still reading, or an Azure machine with no package list, and E2E has neither.
    - **For you on production after release:** aspiring-flamingo and bipedal-sawfish (Ubuntu 22.04, Azure connectors) should show the pill with a reason, never "Up to date", until 22.04's fixes are read.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve, 16 Dec 2026, on production, testing Technology Assets: Twingate Connectors ▸ Patching.

## What's wrong
The two Azure Twingate connectors (aspiring-flamingo, bipedal-sawfish) started sending their installed software through Azure Change Tracking at 20:56: 545 and 550 packages on **Ubuntu 22.04**. Half an hour later the Patching tab listed them with **no missing patches**. The AWS connectors (Ubuntu 26.04) listed 1–16 each. Azure's own Defender still reports an open "Update inetutils-ping" on both machines.

They aren't up to date. Compass **hasn't been able to check them yet**. The only sign of that is small text under each one: *"judged by its last update: Ubuntu 22.04's security fixes come from the Security Feed's Linux distributions (OSV.dev) source, which hasn't read this server's packages yet"*.

Two problems:

1. **"Not checked yet" looks the same as "nothing missing".**
   - The server has no missing patches, a clean severity count, and no badge.
   - The headline figures, the "missing fixes" list, the Behind count and Polaris all leave it out or count it as fine. Polaris's missing-fixes answer lists only servers with something missing, so it said **nothing** about these two, the same as for an up-to-date server.
   - Someone glancing at the tab, or asking Polaris, would think they're patched.
2. **Catching up on a new release is slow.**
   - The first server on a release the Linux fixes source hasn't seen triggers an early read. Good.
   - But one read only gets through a fixed share of the advisories. For a release with hundreds of new packages that leaves the rest, and the next read waits the normal **two hours**. So a new Ubuntu 22.04 server can sit at "not checked yet" for most of a day.
   - Meanwhile every 22.04 server gets the same "hasn't read this server's packages yet" message, with no idea how far along it is.

## What people see after the fix
**Wherever a server's patch level shows** (Patching tab, the technology asset's Overview, Devices/servers lists, Inventory Overview once COM-2587 lands):
- A server Compass can't check exactly yet shows **"Not checked yet"** (grey pill) in place of a count. It is never shown as "Up to date" or with an empty list.
- A short reason sits beside it, in plain words. For example: "Waiting for Ubuntu 22.04's security fixes: Compass is reading them now (about 2,100 of 4,800 read; done by about 23:40)", or "The Linux fixes source is switched off", or "Compass doesn't read fixes for this operating system".
- Where "judged by its last update" is still the fallback, its result reads as **"Last updated 〈date〉"**, a plain fact, and never as up to date.
- The Patching tab gets a **"Not checked yet"** filter and count, like the other statuses.

**In the figures:**
- "Not checked yet" servers are counted on their own: "7 servers checked · 2 not checked yet".
- They are never counted as having 0 missing fixes, so a total says what it covers.

**Polaris:** the missing-fixes answer names every server it **couldn't check** and why, alongside those it checked. Polaris says "aspiring-flamingo and bipedal-sawfish: not checked yet (Ubuntu 22.04's fixes are still being read)". It no longer leaves them out.

**Catching up:**
- When the Linux fixes source still has advisories left to read, it reads again at the next 10-minute check, not two hours later, until it has caught up. Then it returns to every two hours.
- The Security Feed's **Sources** tab shows, for that source, "Catching up: 2,100 of 4,800 advisories read".

## Done when
- [ ] A server whose release's fixes aren't held yet (or whose source is off, or whose OS isn't covered) shows **Not checked yet** with its reason on the Patching tab, the asset's Overview and every other patch-level view. It never shows as "Up to date", "no patches" or an empty list.
- [ ] The Patching tab has a Not checked yet filter and count. Headline counts say how many servers were checked and how many weren't.
- [ ] Polaris's missing-fixes and server answers list servers that couldn't be checked, with the reason. A question narrowed to one such server says "not checked yet, because…", never "0 fixes".
- [ ] The reason says how far the catch-up has got and roughly when it'll be done, while it is under way.
- [ ] A Linux fixes read that leaves advisories unread is due again at the next check (10 minutes), until none are left. Then it goes back to its normal interval.
- [ ] The Sources tab shows a catching-up source's progress.
- [ ] Test: a new release reporting, with more advisories than one read takes, catches up over successive 10-minute reads. Its servers move from Not checked yet to their real missing fixes, with no two-hour gap.

## Notes
- The fallback reason text comes from `core/security_feed/linux_exact.py` `not_covered_reason` (COM-2398). It covers: source off, not asked about this release yet / `state.left` > 0, and asked but found none. Carry the same three cases, plus "OS not covered", into a status field, rather than showing free text only.
- The 22.04 servers show the "hasn't read … yet" message because `covered()` is False for `Ubuntu:22.04` and/or `state.left` > 0. The OSV reader (`readers/osv.py`) reads `PER_READ` = 1500 advisories a run, sorted by id, and `interval` is 2 h. `due_early` (`new_release_reporting`) fires only for a release not yet asked about, so once asked, the rest waits for the interval. Make `due_early` also true while `state.left` > 0. Keep a progress count (`left`, total) in state for the reason and the Sources tab.
- Note: `state.left` > 0 currently makes **every** not-covered release say "hasn't read … yet". Make the reason say which release is waiting.
- `inventory_list_missing_fixes` / `inventory_get_agent_server`: return the servers judged by fallback, with the status and reason (today `servers` lists only servers with something missing). `inventory_get_agent_server` only finds agent servers. Cloud servers with a kept package list (COM-2250) should be findable too, or the missing-fixes tool should answer for them.
- **On the chain:** the patch-level responses get a status (checked / not checked yet + reason + progress), which changes the API and schema.d.ts.
- Fits with **COM-2584** (Patching tab rework: the Not checked yet filter belongs in its filters), **COM-2586** (fix-by targets: Not checked yet is neither overdue nor waiting for a fix), and **COM-2587** (Overview: count Not checked yet separately in the missing-patches figures).
- Production check, 16 Dec 21:18: missing fixes empty for both Azure connectors. The AWS connectors had 16 / 14 / 14 / 14 / 1 / 1 / 1. Defender still has VUL-20627 "Update inetutils-ping_for_linux" (High) open on both Azure machines since 23 Jul.
