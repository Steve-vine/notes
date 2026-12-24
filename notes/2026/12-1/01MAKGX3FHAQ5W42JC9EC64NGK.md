---
id: 01MAKGX3FHAQ5W42JC9EC64NGK
created: 2026-12-24T07:57:58.641108Z
updated: 2026-12-24T08:10:57.426187Z
type: task
title: 'Moving software into the catalogue fails when two Software entries map to the same product (Test Company: Windows Server 2019 and 2012 R2)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2708
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found on 24 Dec on staging (db7667ceb), running COM-2675's software move for real on Test Company at Steve's request.

**What happened**
- The dry run showed the plan:
  - SFT-4 Windows Server 2019 becomes the catalogue entry for Windows Server;
  - SFT-6 Windows Server 2012 R2 stays its own entry, because its release line can't be read;
  - SFT-7 SQL Server 2012 becomes the catalogue entry for SQL Server;
  - SFT-5 Ubuntu has no product in the map.
- Moving for real failed with "Error executing tool security_feed_move_software". Nothing moved: the whole move was rolled back, and the dry run reads the same afterwards.
- The cause, from staging's log (error reference 93fff94ae370): the move creates the company's Windows Server product twice in one go, once to carry SFT-4's Security Feed name (windows_server_2019) and once for SFT-6's (windows_server_2012_r2). The second is refused as a duplicate. Two entries mapped to one product, with both links carried, is exactly the case the move exists for.

**Done when**
- One product is made per product, gaining every feed name the entries carry, whatever order the entries and links come in.
- A product the company already has is reused, not made again.
- A move that still can't finish says why, in words, and never gives a bare error.
- A test with two entries for one product (one becoming a release line, and one that can't), each with its own confirmed link.
- After deploy: Test Company's move runs on staging and matches the dry run.