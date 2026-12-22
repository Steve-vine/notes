---
id: 01MAEP5S5Z7D08CP4G4YD0HMWE
created: 2026-12-22T10:53:53.727704Z
updated: 2026-12-22T13:32:10.706575Z
type: task
title: 'Software move dry run: an "every version" rule can''t move (internal message), and Windows 11 versions like 24H2 aren''t read as release lines'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2688
sprint: shmmcvn
comments:
- id: 01MAEXJST92BY7BVB13J5Q9ZM3
  author: Steve Vine
  at: 2026-12-22T13:03:20.393302Z
  text: |-
    Merged: PR #2675 (83a6c5677). No migration. CI needed two reruns, for two unrelated flaky tests (an SSH channel closing, then a worker timing check).

    What changed:
    - **"Every version" rules now move.** A rule like "Every version of Microsoft Edge" becomes a title rule on the software map that matches the product's name exactly. If any rule still can't move, the dry run says whether it couldn't become a title rule or a catalogue rule, and why.
    - **Windows feature updates are release lines.** For Windows 11 and Windows 10, a version like 23H2, 24H2 or 26H2 is now read as its release line, so Windows 11 Pro 24H2 / 26H2 and Windows 11 Enterprise 23H2 become release lines of Windows 11. They still can't be compared build by build, since the name gives the release line and not the build. A benchmark case guards this.
    - **Every line in the dry run says why, in plain words.** A link to a Security Feed name either says "SFT-n gains the Security Feed name X", or "nothing to carry: it already has that name, so its advisories are already read for it". This covers the "not carried" lines with no reason. An entry whose version names no release line gets a sentence saying so and what to do: give it a version that names its release line, or ask Polaris to propose a version rule. The internal "shared's rule" wording has gone.

    Not on staging yet.
- id: 01MAEZ7KJJ3XNF5ZQVVB459KZT
  author: Steve Vine
  at: 2026-12-22T13:32:10.706378Z
  text: |-
    Pre-UAT recheck, 22 Dec (staging 83a6c5677), E2E Test Company as E2E Admin A: Passed.

    Steps: ran the Polaris software move as a dry run only (security_feed_move_software, dry run). Nothing moved.

    What I saw:
    - The rule "Every version of Microsoft Edge" now moves: it becomes a title rule, "title is “Microsoft Edge” → Microsoft · Edge", with no problem.
    - Windows 11 Pro 24H2 (SFT-28) and 26H2 (SFT-29), and Windows 11 Enterprise 23H2 (SFT-55), each become a release line of SFT-27 Windows 11 Pro (Microsoft · Windows 11), lines 24H2, 26H2 and 23H2.
    - Every line says why:
      - each entry that moves names how its product was found (its title, a Security Feed link, discovered titles) and what it becomes;
      - each link says "… gains the Security Feed name …" or "nothing to carry: … already has the Security Feed name …, so its advisories are already read for it";
      - each problem is in plain words: "no product in the map matches its title or what discovery found" (PHP, FortiOS, Payroll Portal, Rocky, Ubuntu and the other hand-entered entries), and for the "Splashtop updater" rule "none of the titles it matches today has a product in the map: map them first".
    - No rule internals and no "shared's rule" wording. Problems are down from 18 to 14.

    Not exercised: an entry whose version names no release line. E2E has none now, so I couldn't see that sentence.

    No screenshots (a Polaris answer).
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in the pre-UAT pass on 22 Dec (staging d8ad002dc), E2E Test Company, while checking COM-2675 (the dry run only, through Polaris; nothing was moved).

**What happens**
The dry run lists 18 problems. Most are expected: hand-entered entries no product in the map matches. Two look wrong:
- **The rule "Every version of Microsoft Edge"** (match) is a problem with the message "A title rule's op is one of is, starts, contains, pattern". It's one of Compass's own whole-product rules, so it should become a title rule on the software map. The message is about internals, so Steve can't act on it. Production has more rules like this, made with "every version".
- **Windows 11 Pro 24H2 / 26H2 and Windows 11 Enterprise 23H2** (SFT-28, SFT-29, SFT-55) can't become release lines of Windows 11 (SFT-27). The message is "its version (24H2) names no release line: 24H2 isn't shaped as shared's rule reads". For Windows, 23H2 / 24H2 / 26H2 are the release lines. The wording ("shared's rule") is also internal.

**Done when**
- An "every version" match rule moves to a title rule on the software map, or the dry run says in plain words why not and what to do.
- Windows feature-update versions (23H2, 24H2, 25H2, 26H2) read as Windows 11 release lines, so those entries become release lines of the Windows 11 catalogue entry.
- Dry-run problems are worded for a person deciding, with no rule internals.