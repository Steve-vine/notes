---
id: 01M9EAN4TECFXC9MTNJG01FYFQ
created: 2026-12-09T21:16:52.43083Z
updated: 2026-12-10T03:43:27.44709Z
type: task
title: 'Vulnerabilities matching learns across sources: a server matched for one source is the first suggestion for the same server from every other source, and a manual match can also add the name as an alias'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2488
sprint: sb9n123
comments:
- id: 01M9F0QWQC1KKK0F60N1VBN8WR
  author: Steve Vine
  at: 2026-12-10T03:42:51.116554Z
  text: |-
    Pre-UAT (Claude, staging ccc29f4b2, E2E Test Company): **Passed** for what staging can show.

    - "Also add as an alias": in the Matches tab's Edit, choosing an asset brings up "Also add preuat-2484-aliased as an alias of AST-85", ticked, with its explanation. It isn't there until an asset is chosen.
    - Saving an Edit with it ticked added "preuat-2484-ipnamed" to AST-86's aliases. That's logged as "updated technology asset AST-86 … (from a vulnerability match)", aliases before and after.
    - After the match was deleted, Unmatched suggested AST-86 again, "Suggested by its alias preuat-2484-ipnamed". That's expected: the alias stays on the asset.
    - Something for you to decide: deleting a match doesn't remove an alias its Edit added, so the server is suggested back to the same asset. If the match was wrong, someone has to remove the alias by hand. I've left it as designed.

    Couldn't check:
    - "matched for <source>" first suggestions and two sources disagreeing: staging has only one source (Nessus) with servers. The tests cover both.
    - The bulk Accept tick box, one alias per asset: no targets on staging have exactly one suggestion.
    - Polaris: needs the AI provider.

    Screenshot: ~/compass-uat/sb9n123/COM-2488/2488-alias-tick.png
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 9 Dec. Follows COM-2484 (suggestions). Each source's view of a server is matched separately: matching Automox's MPATLHVHOST1 to AST-1 teaches Compass nothing about Azure's "mpatlhvhost1" or Nessus's. Matching once per server should cover every source.

## What people see
**On Unmatched:** a target whose name (capitals ignored, short form of a full name) is already matched to an asset **for another source** gets that asset as its **first** suggestion:
- "Match with AST-1 MPATLHVHOST1 · matched for Automox"
- It ranks above own name, alias and IP (COM-2484's order).
- If two sources matched the same name to different assets, both are shown, each saying which source. Neither is preferred.

**When matching by hand** (the Match button, a suggestion button, or the Matches tab's Edit, COM-2485), a tick box: **"Also add MPATLHVHOST1 as an alias of AST-1"**.
- It's ticked by default when the name isn't already the asset's own name or one of its aliases.
- If ticked, the alias is saved (logged as an asset change, "via a vulnerability match"), and Unmatched is checked again straight away. Targets from other sources with IP + that name then match automatically. The rest get the suggestion.
- The duplicate-alias warning (COM-2484) applies.

**Accept suggestions** (bulk) offers the same tick box, once for the whole selection.

## Done when
- [ ] With Automox's MPATLHVHOST1 matched to AST-1, Azure's mpatlhvhost1 and a Nessus mpatlhvhost1.corp.local each show "Match with AST-1 MPATLHVHOST1 · matched for Automox" first.
- [ ] Conflicting matches from two sources show both suggestions, each naming its source.
- [ ] "Also add as an alias":
  - saves the alias and logs it
  - rematches straight away
  - isn't offered when the name is already the asset's name or alias
  - the bulk version adds one alias per asset matched
- [ ] Polaris's suggestions say "matched for <source>". Polaris can match with the alias option, after saying so.

## Notes (implementation)
- Suggestion key: placed targets' identity, short name and names, mapped to container_id and source label, from `vulnerability_targets` where state = placed. Computed when listing, as COM-2484's suggestions are.
- Alias write goes through the asset update path, so the activity log and rematch apply.
- **On the chain** (API: suggestion source; place gains add_alias). Stacks on COM-2484. Can go in with COM-2485.
