---
id: 01M92QP7VRMSKYS7HTRF3RCF99
created: 2026-12-05T09:13:46.616511Z
updated: 2026-12-05T11:13:01.843926Z
type: task
title: The standard filter bar (views, filters, result bar), first on Vulnerabilities Register and Unmatched
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2446
sprint: s5b5ggc
comments:
- id: 01M92YGJJQD68QVE9FWHZ2QM0M
  author: Steve Vine
  at: 2026-12-05T11:13:01.007842Z
  text: |-
    Built and merged: PR #2445 (squash cd60b60c8). The server change (several values per filter) is on the chain, but there's no migration. It was held up only by CI's withdrawn SQL Server image, fixed in COM-2451.

    What people now see on Vulnerabilities ▸ Register and Unmatched:
    - State is a row of views with counts: Open · Awaiting retest · Fixed · Accepted · False positive · All (Logged in error appears when that switch is on). On Unmatched, Waiting / Ignored are views with counts.
    - One filter row: a 280 px search, then dropdowns reading "Severity All ▾". A set dropdown turns to the accent colour with a × to clear it, and each option shows how many it would give.
    - Several Severities, Kinds, Systems or Sources can be chosen at once, shown as "Critical, High +1". Totals, page bar, Export CSV and bulk "Select all" all follow them.
    - Age sits behind "More filters (1)". "Clear filters" appears once anything is set.
    - A result bar under the filters: "6,309 open vulnerabilities", or "42 of 6,309 open vulnerabilities match, in 12 issues". Overdue only, Self-accepted only and Logged in error sit on the right, then a divider, then Group by issue.
    - Choosing rows turns that bar into the bulk bar in place: "3 selected · Select all 42", the actions, Clear selection. Unmatched works the same way: "791 targets waiting to be matched to a system".
    - Export CSV is in the page header, left of Import. The page bar at the bottom shows only the position ("1–50 of 42").
    - Polaris can ask for several severities, kinds, systems or sources at once, and can filter by source.

    Decisions for Steve (can be overruled):
    - "All" is the last State view, and its count is the shown states added up.
    - "Show logged in error" is renamed "Logged in error", among the narrowing switches.
    - Clear filters clears row 2, the search, Overdue only, Self-accepted only and any narrowing a link set. It leaves the view, Logged in error and Group by issue alone.
    - Wording: "N selected" (was "N chosen"); "Select all 42" (was "Select all 42 that match").
    - Speed: choosing a source makes the facets about 3× faster on 65k rows (1.45 s → 430 ms). Several values cost the same as one, and the new filters use indexes.

    The conventions brief has a new "The filter bar" section. The conventions test now fails any new hand-made filter area; screens not yet moved are on an allowlist that 2447–2450 shrink.

    Look and spacing in light and dark, a narrow window, and the multi-value counts are for pre-UAT on staging.
assignee: steve
label:
- improvement
priority: high
task_status: review
---
**From Steve, 5 Dec.** The filter area at the top of lists looks and behaves differently from screen to screen. Steve drew one standard layout. **Design:** https://claude.ai/code/artifact/a76eb7fb-a3f6-4d35-a179-dbae5d1f6834 ("Compass list filters"). It has an anatomy board plus Discovered, Register and Unmatched redrawn in it. This task builds the standard bar and applies it to the **Vulnerabilities Register and Unmatched**. Four follow-on tasks roll it out to every other list.

## The standard bar (from the design)
**Row 1, Views (optional):** a segmented control with counts, for mutually exclusive slices (Open / Fixed / Accepted / All; Waiting / Ignored). Always first, always on the left.
- With two groups, type comes first, then status, with a divider between them (Discovered: Resources | Software, then Awaiting / In Inventory / Discarded / Rules).

**Row 2, Filters:**
- The search box comes first, fixed at 280 px.
- Then the dropdowns, in order of use.
- Then **"Clear filters"**, which appears once anything is set.
- Nothing else sits in this row: no switches. It stays on one line.

**Row 3, Result bar:**
- **Left:** what you're looking at, in words and counts: "6,309 open vulnerabilities"; when filtered, "42 of 6,309 open vulnerabilities match".
- **Right:** every switch. Narrowing ones come first (Overdue only, Self-accepted only, Logged in error), then a divider, then display ones (Group by issue).
- **With rows selected, the bar becomes the bulk-action bar in place:** "3 selected · Select all 42" on the left and the actions on the right, so nothing jumps.

**One control, one look:**
- Every dropdown reads "Label Value ▾" and is 36 px high.
- At its default ("All") the value is muted. Once set, it turns accent-coloured, shows the value, and has a × to clear it.
- Counts live inside the control: the facet counts in the options, and the counts in the views.

**Page actions** (Export CSV, Import, Record…) go in the **page header** beside the title, with Export left of Import, never in the filter rows.

**Spacing:**
- 8 px between controls in a row, 12 px between rows.
- 16 px from the tab line to row 1.
- 0 px from the result bar to the table header: the bar is the table's top edge.

## Steve's decisions (5 Dec)
1. **The count is in both places on a paged list.** The result bar says what the filters produced, in words. The bottom page bar (COM-2437) keeps only your position ("1–50 of 42"). This supersedes the IA line "not repeated above the rows": update `brief/information-architecture.md` → "The page bar" and the frozen-head section to match.
2. **Every one-at-a-time chip row becomes Row 1 views** (QuickChips). So does a status dropdown that is really one-at-a-time, such as the Register's **State**, which moves up to Row 1 as the design shows.
3. **A long Row 2 gets a "More filters (n)" dropdown** at the end. The most-used filters (about 5) show in the row and the rest sit behind the dropdown. **A filter that's set always shows in the row.** The Vendors register already works this way: generalise it into the kit.
4. **Lists inside a window, a card or a record's page use the same controls but skip rows they don't need** (often no views; the result bar only when there are switches or a selection).

## Smaller decisions (taken, Steve can overrule)
- **Colours follow the light or dark theme.** The design is drawn in dark; use theme colours, not its hexes.
- **A checkbox in a filter row becomes a switch** in the result bar.
- **A date filter becomes a dropdown** ("Occurred: Any ▾") with the dates inside.
- **The Columns button** sits at the far right of the result bar.
- **Summary cards stay above the filter bar**, unchanged. Where they filter today, they still do.
- **A dropdown set to several values** shows the first one or two names, then "+2".
- **Filters stay in the address**, as now (COM-792).

## On the Register and Unmatched
- **Register:**
  - Row 1 is State (Open / Fixed / Accepted / All), with counts.
  - Row 2 is search plus Severity, Kind, System, Source, Owner and Age.
  - Row 3 holds "N open vulnerabilities" and the switches (Overdue only (n), Self-accepted only (n), Logged in error | Group by issue).
  - The bulk bar and "Select all N that match" (COM-2438) move into the result bar.
  - Export CSV moves to the page header, left of Import, beside + Record a vulnerability.
- **Severity, Kind, Source and System allow several values,** like the Gaps filters do today. The register is paged by the server, so its list, count and facets must accept several values: **an API change, so this task joins the chain.**
- **Unmatched:**
  - Row 1 is Waiting / Ignored, with counts, moved from the right-hand end.
  - Row 2 is search plus Source and Kind.
  - Row 3 reads "791 targets waiting to be matched to a system", and holds the bulk bar when targets are selected.

## Notes
- The kit lives in `components/kit/filters.tsx` (`FilterBar` is used in 87 files, `FilterButton` in 67, `QuickChips` in 17). Evolve these, or add `ViewsBar` / `ResultBar` / `MoreFilters`, so the rollout tasks are mostly swapping parts.
  - Today's bulk bars are hand-made per area: `vulnerabilities/BulkActions.tsx`, `UnmatchedBulk.tsx`, Checks `BatchBar`, Content's Bulk* buttons. Make one result-bar-as-bulk-bar.
- `brief/information-architecture.md`: rewrite the Filter bar entry in the kit section (:701-716) and add a "The filter bar" convention section, with the three rows, one look, page actions in the header, the spacing, and the four decisions above.
  - Mind the toggle rule at :102-127: switches stay `w="fit-content"`, with no wrapper.
- `screen-conventions.test.ts`: add rules that catch new hand-made filter areas, for example: no `Switch` or `Checkbox` in a filter row outside the result bar; no `QuickChips`; no Export/Import buttons inside the filter bar.

## Done when
- On staging, the Register and Unmatched match the design's boards, in light and dark.
- Views, filters, Clear filters, More filters (where the row is long), the result bar's wording and counts, and the bulk bar in place all work. Several severities can be chosen, and the totals and page bar agree.
- The conventions brief is updated, and the conventions test catches a hand-made filter area.
- Vitest covers the kit parts; integration tests cover the multi-value filters, counts and facets on the server.