---
id: 01MAVYVP3XECWDAVD2RQ7632S1
created: 2026-12-27T14:35:47.70958Z
updated: 2026-12-27T14:35:58.353974Z
type: task
title: The software move carries a Software entry's Security Feed link once, never again after a person takes the name off
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2741
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Found 27 Dec 2026** on production (Moneypenny, v0.63.0).

**What happened.**
- The real Software move carried three confirmed Security Feed links from old Software entries onto products: SFT-16 `microsoft:windows_10_1507` and SFT-20 `microsoft:windows_server_2003` onto Windows Server, SFT-199 `oracle:mysql` onto MySQL Workbench. All three are wrong (Steve had removed the two Windows names from Windows Server that morning; `oracle:mysql` is MySQL Server's name).
- They were taken off straight after the move (security_feed_set_product_feed_names, Steve's decision).
- A dry run of the move **afterwards still lists the same three links as "carried"**: the old entries keep their links, so every later run of the move (it's run again once COM-2740 is released, and before COM-2682 retires the old rules) puts the names back.

**Fix.**
- A link the move has carried onto a product is recorded as carried (or taken off the old entry), so a later run doesn't carry it again. A name a person took off the product after it was carried stays off.
- The dry run says so for such a link ("carried on <date>; taken off the product since — not carried again").
- No code that names a product or service. Prefer no migration; if one is needed (to record that a link was carried), it's on the chain — say so.

**Done when**
- A test: run the move, take a carried name off the product, run the move again: the name stays off, and the dry run reports the link as already carried.
- On production after release, Moneypenny's dry run carries none of SFT-16, SFT-20 or SFT-199's links.
- Note in the PR whether it's independent or on the chain.