---
id: 01MA9CQ0DPZV7P204G1V13QNWZ
created: 2026-12-20T09:32:20.278928Z
updated: 2026-12-20T11:48:56.418969Z
type: task
title: 'Software page: Security becomes two standard lists, Advisories and Vulnerabilities, each a paged, filtered list in the register''s frame, like every other list tab'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2645
sprint: szastez
blocked_by:
- 01MA9AA5PVS4R4Z2GNH710VSBY
- 01MA9CG1KH253W787671M7R3WX
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
Asked by Steve on production, 20 Dec 2026, on Software ▸ SFT-30 .NET 8 ▸ Security: "change the security tab to use the standard paged/filtered list used everywhere else."

## Today
The Security tab stacks two cards that scroll with the page: Security advisories (up to 100, most urgent first, with no search, filter, sort or paging; "Showing the 100 most urgent of n") and Open vulnerabilities (every open one, unpaged). Deployed on and Devices on the same page already use the standard list (COM-2573), so Security is the odd one out.

## What people see after
The page's tabs become **Overview · Deployed on · Devices · Advisories · Vulnerabilities · Relationships · History**. Each list holds one thing, the way the technology asset's Security tab became Vulnerabilities (COM-2572), and Access Control shows one list at a time (COM-2596). An old `?tab=security` link lands on Advisories.

Both lists take the register's frame while open (*A detail page's list tab takes the frame*). The page header and tabs stay put; the list's views, filters and result bar stay put under them; the rows scroll beneath sticky column headings; the page bar sits at the foot (50/100/200/500 per page, page in the address).

**Advisories** (the Security Feed's view):
- One line above the views says what it's judged as: "As the Security Feed names it: Microsoft · .NET", plus "6 advisories say no versions Compass can compare: decide on Security Feed ▸ Matches" where that applies.
- **Views:** All · Affected · To check (release line affected, versions can't be compared, versions not stated), each with its count. COM-2643 later adds Not patched / Patched here.
- **Filters:** search (CVE or title), Severity, Published (date dropdown). A **Known exploited only** switch in the result bar.
- **Result bar:** "88 advisories", or "12 of 88 advisories match".
- **Columns:** Advisory (CVE linked to the feed item, title under it, Known exploited mark), Severity, Affected versions, Fixed in, Installed (verdict plus COM-2644's "n assets affected" link to its window), Published. Advisory, Severity and Published sort; the default is most urgent first, as today.
- Not linked to a feed product, marked Not tracked, not deployed, or no right to see the Security Feed: the tab shows today's sentence in place of the list.

**Vulnerabilities** (the Register's view): the same list as the technology asset's Vulnerabilities tab (COM-2572), narrowed to this software.
- **Views:** Open · Overdue · Awaiting retest · Fixed · All.
- **Filters:** the Register's filters minus Software (Severity, Source, Assignee…), plus System, since one piece of software runs on many.
- **Columns:** Vulnerability, Severity, System (linked to the technology asset; "Company-wide" where none), State, Fix by. Open in Vulnerabilities stays in the result bar.
- Shown only to people who can see the Register.

## Done when
- [ ] On production after release, SFT-30 .NET 8 has Advisories and Vulnerabilities tabs and no Security tab. `?tab=security` opens Advisories.
- [ ] Advisories shows 50 a page with the page bar fixed at the foot. Search "CVE-2026-111497" finds the one advisory. Severity Critical plus Known exploited only narrows it, and the counts in the views and the result bar agree. The 100-row cap and "Showing the 100 most urgent" are gone.
- [ ] Vulnerabilities opens on Open with the four VUL-4775x .NET 8.0.29 records, and Fixed shows the closed ones.
- [ ] While either list is open, the header and tabs stay put and only the rows scroll. Overview and the other card tabs still scroll whole.
- [ ] Pre-UAT on staging: an E2E Software entry linked to a feed product. Both tabs page, search, filter and sort, and the screen-conventions test passes.

## Notes
- **On the chain**: Advisories pages and filters on the server. `GET /software-assets/{id}/security` gains offset, page size, view, severity, known exploited, published and search, with view and filter counts, and stops returning every advisory (today's read for .NET 8 is about 600 KB). Regenerate schema.d.ts. Vulnerabilities should only need the Register's read with its software filter (front end), as COM-2572 did for assets. If it needs more, it joins the chain.
- Polaris `inventory_get_software_asset` keeps its summary. Inventory is at 127 of 128 Copilot tools, so don't add a tool.
- Order: after COM-2642 and COM-2644 (its link goes in the Installed column), before COM-2643 (Not patched / Patched become views on this list).
- Also update `brief/information-architecture.md` → *A detail page's list tab takes the frame*: from now on **every list on a page uses the standard list** (frame, views, filter bar, result bar, page bar), and a page never stacks several lists in cards on one tab (Steve, 20 Dec). Name Software ▸ Advisories and Vulnerabilities beside the technology asset tabs as examples.
- **Don't start yet**: log-only session; Steve gives the word to build.