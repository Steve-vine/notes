---
id: 01M9XXNTPWG167DYNQ2TY9V3VV
created: 2026-12-15T22:37:54.268518Z
updated: 2026-12-16T02:31:49.208758Z
type: task
title: 'Technology asset: the Security tab becomes Vulnerabilities, a full list in the standard layout with the fixed page bar; Secrets get their own tab when there are any'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2572
sprint: szastez
blocked_by:
- 01M9XXHDR2354JKAE72NZMCZY2
comments:
- id: 01M9Y75MZ4CPZEY5VTYE6SZ9VX
  author: Steve Vine
  at: 2026-12-16T01:23:49.86038Z
  text: |-
    Done — merged in PR #2565. Not on staging yet; it goes with the rest of the sprint.

    What people see on a technology asset:
    - The tabs are now **Overview · Software · Vulnerabilities · Configuration · Patching · Secrets · Relationships · Access · History**. The Security tab is gone, and an old Security link lands on Vulnerabilities.
    - **Vulnerabilities** is the register for this asset, in the register frame, a page at a time from the server:
      - views: Open · Overdue · Awaiting retest · Fixed · All, each counted;
      - the register's filters except System (Severity, Kind, Source, Owner, Age) and a search;
      - sortable columns, with rows like the Register's;
      - its tab count is the open ones, coloured by the worst severity;
      - "Open in Vulnerabilities →" opens the full register on this asset, for ticking and bulk changes.
    - **Secrets** is its own tab, read-only, shown only when the asset uses some: Ref, Secret, Kind, Last rotated, Next due, with search and sort.
    - The Overview's vulnerabilities health line opens the Vulnerabilities tab.

    Checks: typecheck, lint and format clean; 777 front-end tests passed; CI green.
- id: 01M9YB24PRA313AQJMTMBVNM14
  author: Steve Vine
  at: 2026-12-16T02:31:49.20855Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company): **Passed.**
    - srv-rig-ubuntu (AST-69) ▸ **Vulnerabilities 59**:
      - views Open 59 · Overdue 2 · Awaiting retest 0 · Fixed 1 · All 61;
      - Severity / Kind / Source / Owner / Age filters and a search;
      - sortable headings;
      - 1–50 of 59, page 2, with the page bar fixed at the foot while the rows scroll and the header and tabs stay put;
      - Overdue shows the 2 overdue (VUL-35, VUL-45);
      - "Open in Vulnerabilities →" opens the register on this system.
    - An old `?tab=security` link opens Vulnerabilities. There's no Security tab any more.
    - web-1 (AST-32) ▸ **Secrets 2**: SEC-3 Webhook secret (due in 323 days) and SEC-2 Stripe live key (Overdue by 41 days), with Ref / Secret / Kind / Last rotated / Next due. Each opens the secret.
    - AST-69 uses no secrets, so it has no Secrets tab.
    Screenshots: ~/compass-uat/sprint-141/COM-2572/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing Technology Assets, 15 Dec 2026. Follows COM-2570 and COM-2571. Secrets: Steve chose their own tab, shown only when the asset has any (15 Dec).

## What's wrong
After COM-2571, a technology asset's Security tab holds two cards: Vulnerabilities and Secrets. The Vulnerabilities card lists only the most severe open ones ("The 5 most severe of 919. All of them are in Vulnerabilities"). To see the rest you leave the asset for the Vulnerabilities register. It has no views, filters, search or paging, unlike every other list.

## What people see
The tab bar becomes: Overview · Software · **Vulnerabilities** · Configuration · Patching · **Secrets** · Relationships · Access · History. Each tab shows only when it has something, as now.

### Vulnerabilities tab
- The Security tab is renamed **Vulnerabilities**.
- Its count is the open vulnerabilities, coloured by the most severe ("Vulnerabilities 919" in red when any is critical).
- It shows to whoever can view vulnerabilities, when the asset has any (open or closed). It doesn't show to anyone who can't.
- The Overview's Vulnerabilities tile and the Security health line open it.

It uses the standard list layout (COM-2570). The header, tabs, views, filters and search **stay put**, the rows **scroll** under sticky column headings, and the page bar is **fixed at the bottom** ("1–50 of 919", page numbers, Per page). Views, filters, search, sort and page are kept in the address under their own keys.
- **Views (state):** Open (default) · Overdue · Awaiting retest · Fixed · All, with counts. These are the overdue and awaiting retest pills, now as views.
- **Filters:** Severity, Kind, Source, Owner, Age, as on the Vulnerabilities register. System is left out, because it's this asset.
- **Search:** reference, title, CVE.
- **Columns:**
  - Ref;
  - Title, with its CVE or other reference beside it as on the register;
  - Severity;
  - Kind;
  - Source;
  - Owner;
  - Due / Overdue;
  - State.
- The headings sort. The default is most severe first, then the most overdue.
- A row opens the vulnerability, as on the register.
- **Open in Vulnerabilities →** stays in the head, opening the register filtered to this system, for ticking and bulk changes, which stay on the register.
- Empty states: "Nothing open." (Open view) and "No vulnerabilities match." in the body, with the bar showing only the count.

### Secrets tab
- The Secrets card (the keys this system uses) becomes its **own tab, Secrets**, after Patching.
- **It shows only when the asset has secrets**, and only to whoever can view secrets, as the card does now. With none, there's no tab.
- Its count is how many secrets the system uses.
- It's the standard list table in the same layout as the other list tabs:
  - a search at the top;
  - columns: Ref and name (linking to the secret), Kind, and the rotation dates the Secrets register shows for each (last rotated, next due, Overdue where it is);
  - the page bar fixed at the bottom, showing just the count when there's one page.
- It stays read-only, as the card is. Secrets are added and linked to systems in the Secrets register.

## Done when
- [ ] On production, MPATLHVHOST1 (AST-1, 1,448 open) shows a Vulnerabilities tab paging all of them with the fixed bar, and the counts add up to the register filtered to that system.
- [ ] Views, filters, search, sort and page work and survive a reload, and changing any goes back to page 1.
- [ ] No "Security" tab remains. Old `?tab=security` links land on Vulnerabilities.
- [ ] An asset that uses secrets shows a Secrets tab listing them, each opening the secret. One that uses none shows no Secrets tab. A person without secrets access sees no Secrets tab.
- [ ] A person who can't view vulnerabilities sees no Vulnerabilities tab and no tile, as now.
- [ ] `brief/information-architecture.md` (*An asset page*) lists the tabs. `screen-conventions` and the Browser smoke pass.

## Notes
- **Independent** if the existing reads are enough. The register's read already filters by system, state, severity, kind, source and owner, and pages on the server. The secrets read already filters by the system using them. If something the tabs need isn't there, the task joins the chain.
- Stacks on **COM-2571**, which leaves the Security tab holding just these two cards. Build after it.
- Code: `inventory/SecurityTab.tsx` (rename / replace), `vulnerabilities/SystemVulnerabilitiesCard.tsx` (the top-5 card; the User Portal's asset card uses its row and keeps working), `vulnerabilities/RegisterTab.tsx` (filters, columns, `SortableTh`, paging to follow), `secrets/SecretsCard.tsx` (`useSecrets(company, { usedBy })`, nothing without `secrets.view` or with none; the vendor page keeps the card), the tabs and `securityTab()` count in `pages/ContainerDetailPage.tsx`, `ANCHORS.vulnerabilities` landing in `technologySignals.tsx` / `TechnologyOverview.tsx`.
