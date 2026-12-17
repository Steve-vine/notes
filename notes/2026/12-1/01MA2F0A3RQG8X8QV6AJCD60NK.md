---
id: 01MA2F0A3RQG8X8QV6AJCD60NK
created: 2026-12-17T16:57:41.240435Z
updated: 2026-12-17T17:08:22.094255Z
type: task
title: Polaris matching one piece of discovered software to an entry that already has its own replaces what was there, instead of counting it as part of the entry
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2600
sprint: szastez
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found 17 Dec 2026 while matching Ubuntu's built-in Python to the Ubuntu entries in production. Found by reading the code; nothing was damaged, because "match several" was used instead.

## What's wrong
Ask Polaris to match one piece of discovered software to a Software entry that already has its own, and the new one **replaces** it. Example: "match Python 3.12 (Ubuntu 24.04) to SFT-10 Ubuntu 24.04 LTS":
- SFT-10 stops being matched to Ubuntu 24.04 and is matched to Python instead
- Ubuntu 24.04 goes back to awaiting a decision
- the entry's deployed-on list, support dates and Security Feed matching follow Python, not Ubuntu
- nothing warns the person, and the answer reads as a success

Every other route gets this right and counts the new software as **part of** the entry: Match all to an entry, Accept suggestions, Move, and rules.

**On screen it can't happen today**, because the Match window leaves out entries that already have their own software. That has its own cost: a single Match can't reach SFT-10 at all, and doesn't say why. The way round is to tick the row and use Match all to an entry.

## What people see after the fix
- Matching one piece of software works the same everywhere: an entry with none of its own is matched to it; an entry that has its own counts it as part of it.
- Polaris says which of the two happened.
- The Match window on screen lists every entry, and says when the software will be counted as part of one.

## Done when
- [ ] Polaris matching one piece of software to an entry with its own leaves the entry's own match, support dates and deployed-on list unchanged, and counts the new one as part of it
- [ ] Polaris matching to an entry with none of its own still claims it, as now
- [ ] Polaris's answer says "matched to" or "counted as part of"
- [ ] The on-screen Match window can choose an entry that already has its own software, and says it will be counted as part of it
- [ ] An entry whose own match is an old release without its edition that nothing reports any more is still replaced, as today (COM-2366)
- [ ] No route can silently replace an entry's match that is still found: the save itself refuses or counts it as part, so a future caller can't repeat this
- [ ] A test covers the Ubuntu and Python case through Polaris's single match
- [ ] The entry's activity says what was counted as part of it

## Notes
- Cause: `inventory_match_software_suggestion` (`assistant/tools/inventory_software.py`) sends `PATCH /software-assets/{id}` with `discovery_key`; `api/v1/software_assets.py` sets it over whatever is there, then `software_filing.changed_by_person` records it.
- The right behaviour already exists in `core/discovery/software_moves.py` (`_into`, with `_stale` for the COM-2366 case) and in `match-several` (`api/v1/discovered_several.py`). Best fixed by sending single matches down the same path.
- On screen, `useMatchSoftware` sends the same PATCH. It is safe only because the Match window, the suggestions (`software_view._offered`) and the Add form all leave out entries with their own software.
- That same filter is probably why some suggested matches are poor (Windows Server 2025 suggesting Windows Server 2003): the better entries already have software, so they aren't considered. See COM-2599.
- Worth checking production's activity log for Software entries whose match was changed through Polaris, in case it has already happened.
- Independent if fixed behind the existing calls; on the chain if the API changes.
