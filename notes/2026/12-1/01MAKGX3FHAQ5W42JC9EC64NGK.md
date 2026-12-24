---
id: 01MAKGX3FHAQ5W42JC9EC64NGK
created: 2026-12-24T07:57:58.641108Z
updated: 2026-12-24T08:53:27.033492Z
type: task
title: 'Moving software into the catalogue fails when two Software entries map to the same product (Test Company: Windows Server 2019 and 2012 R2)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2708
sprint: shmmcvn
comments:
- id: 01MAKJNTYWHT3PXFBKE14N6P6Z
  author: Steve Vine
  at: 2026-12-24T08:28:57.691939Z
  text: |-
    Fixed in PR #2695, merged to main as 46298345 on 24 Dec. Not deployed yet.

    What changes:
    - The move now sets up each product once, however many Software entries and Security Feed links name it, and gives it every feed name they carry, with no duplicates and in any order. On Test Company, Windows Server gets both windows_server_2019 and windows_server_2012_r2.
    - If the company already has its own copy of the product, the move reuses it and adds the new names.
    - Two entries on the same release line give that line only once.
    - If a move still can't finish, it says why in plain words, for example "The move couldn't finish: … Nothing was moved. Run the dry run again …". Polaris passes the same words on. It never gives a bare error.

    Tests: three Windows Server entries, each with its own confirmed link. 2012 R2 can't become a release line, 2019 is the catalogue entry and 2022 becomes a release line. The move succeeds and matches the dry run, there is one product with all three feed names, and a second run moves nothing twice. A second test covers a product the company already has. Against the old code, the first test fails with the same duplicate error staging gave.

    Still to do after deploy: run Test Company's move on staging and check it matches the dry run.
- id: 01MAKM2NVSSNYXT56A5XEDGC1Q
  author: Steve Vine
  at: 2026-12-24T08:53:27.033239Z
  text: |-
    **Pre-UAT: Passed.** Checked on staging 462983458 on 24 Dec at 08:40, after deploying at 08:30; smoke and Browser smoke are green.

    - Test Company's software move, run for real through Polaris, now finishes ("moved": true), and every line matches the dry run:
      - SFT-4 Windows Server 2019 is now the catalogue entry for Microsoft · Windows Server.
      - SFT-7 SQL Server 2012 is now the catalogue entry for Microsoft · SQL Server.
      - SFT-6 Windows Server 2012 R2 stays its own entry: its release line can't be read.
      - SFT-5 Ubuntu 24.04 has no product in the map.
    - The company has exactly **one** Windows Server product, carrying both Security Feed names: windows_server_2019 and windows_server_2012_r2.
    - Running the dry run again shows SFT-4 and SFT-7 as "already moved", with nothing left to carry. A second run would change nothing.
    - SFT-4 keeps its reference, support dates and discovery match, and reads "catalogue entry for microsoft/windows-server".
assignee: steve
label:
- bug
priority: high
task_status: review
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