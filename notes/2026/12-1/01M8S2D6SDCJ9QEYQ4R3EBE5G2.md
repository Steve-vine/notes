---
id: 01M8S2D6SDCJ9QEYQ4R3EBE5G2
created: 2026-12-01T15:08:40.621727Z
updated: 2026-12-02T02:19:24.149224Z
type: task
title: 'Two pick boxes briefly show the wrong name for what''s chosen: the Access Graph''s starting point (a long ID while the graph loads) and the Security Feed''s Vendor and Product filters (a lowercase code)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2348
sprint: s5b5ggc
comments:
- id: 01M8T0X7MX6NAMC3WBNGM4SVFD
  author: Steve Vine
  at: 2026-12-02T00:01:43.069264Z
  text: |-
    Built and merged: PR #2369 (12cfc722e on main). Screen only; built in the same pass as COM-2347.

    Reproduced first on staging, as E2E Admin A:
    - The Graph's starting-point box showed the root's ID before its name when opened from a link.
    - The Feed's pills from a link stayed "fortinet" and "microsoft · windows server 2019" **for good**, not just for a quarter second as the task said.

    What people now see:
    - **Access ▸ Graph:** after picking someone, the starting-point box keeps their name while the graph loads ("Name (sign-in)" when two people share a name). Clicking a node shows its name straight away, and changing Up/Down/Both, depth or company keeps the name. Opening from a link or "View in graph" shows the person's, group's or business role's name before the graph arrives. A starting point the directory doesn't know leaves the box empty, never an ID.
    - **Security Feed ▸ Feed:** a freshly picked Vendor or Product pill shows its proper name ("Microsoft · Windows Server 2022") and keeps it. Opened from a link or a refresh, the pills show proper names; while one is being looked up, it reads as the feed writes it ("PHP", "Microsoft · Windows Server 2019"), never the lowercase code.

    Notes:
    - A directory role or device opened from a link has no name until its graph loads, so the box is briefly empty.
    - The stand-in name while looking up follows the server's rules for ordinary words, so a special spelling like "FortiOS" can briefly read "Fortios".
    - Every new test fails on the old code.
- id: 01M8T8SB3NRC741XZ8SY20DAA0
  author: Steve Vine
  at: 2026-12-02T02:19:24.148991Z
  text: |-
    Pre-UAT: **Passed.** Staging 958a8994e, as E2E Admin A in E2E Test Company. I recorded what each box showed every few milliseconds.

    **Access ▸ Graph:**
    - **After picking Aaron Eagles,** the box read "Aaron Eagles" from the pick onwards and never changed. The first graph load failed with a network blip in the test browser, and the box still kept the name (before the fix, an ID stayed).
    - **Opened from a link** (?root=…): the box was empty for a moment, then read "Aaron Eagles". For a group link it read "Twingate.Department.Tech.QA". It never showed an ID.
    - **Changing Up, Down and depth 3→2:** the name never changed.

    **Security Feed ▸ Feed:**
    - Picking Vendor **Microsoft** and Product **Microsoft · Windows Server 2019** showed the proper names straight away.
    - Opened from a link, both pills read "Microsoft" and "Microsoft · Windows Server 2019" on first display, never lowercase.
    - From a Fortinet link, the product read "Fortinet · Fortios" for about 0.4 seconds, then "Fortinet · FortiOS", as the build note said.

    Small observation, not a failure: opening the Graph from a link always logs one failed lookup in the browser console. It is a "not found" on the user lookup for a group, or the group lookup for a person, because both are tried. Nothing shows on screen. The Browser smoke doesn't open Graph links, so it isn't affected.

    Screenshots: ~/compass-uat/sprint-136/COM-2348/
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (screen only). Steve, 1 Dec, testing production. Found by the pick-box sweep that followed COM-2345, from reading the code. Cosmetic: nothing wrong is saved or shown in the results.

## What happens
1. **Access ▸ Graph ▸ the starting-point box.** While a graph is loading, the box shows the chosen person's or group's long ID instead of their name. That happens after picking someone, when the page opens from a link, and on each change of Up/Down/Both, depth or company that isn't already loaded. If the graph fails to load, the ID stays.
2. **Security Feed ▸ Feed ▸ Vendor and Product filters.** For about a quarter of a second after a pick, and whenever the filter comes from a link or a refresh, the pill shows a lowercase code such as "microsoft · windows server 2019" instead of "Microsoft · Windows Server 2019".

## What people should see
Both boxes show the proper name from the moment something is chosen, including when the page is opened from a link.

## Technical (for the PR)
- `access/AccessGraphPage.tsx` around :287: the Current option is labelled `graph?.root.name ?? root`. Keep the label the option had when picked, or the previous root's name. On a link, resolve the root's name by ID rather than waiting for the graph.
- `securityFeed/feed/FeedTab.tsx` around :629: an empty search is never run (two characters minimum), and the slug fallback in `data` overrides Mantine's remembered label. Remember the vocabulary label of each picked value, and on a link resolve it from the vocabulary.

**Done when:** on staging, as E2E Admin A in E2E Test Company: the Graph's starting-point box shows a name, never an ID, after a pick, on a link and while changing direction or depth; the Feed's Vendor and Product pills show proper names straight after a pick and when opened from a link; and vitests cover both.