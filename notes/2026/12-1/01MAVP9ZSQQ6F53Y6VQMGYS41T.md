---
id: 01MAVP9ZSQQ6F53Y6VQMGYS41T
created: 2026-12-27T12:06:19.191777Z
updated: 2026-12-27T13:20:42.014863Z
type: task
title: A company's own copy of a product keeps the shared product's server and one-copy settings
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2739
sprint: shmmcvn
comments:
- id: 01MAVPYF644A7KC0HQVP5KTWF9
  author: Steve Vine
  at: 2026-12-27T12:17:30.308009Z
  text: |-
    PR: https://github.com/RootCause-IT/compass/pull/2729 (auto-merge set). Independent: no migration and no API change.

    What changes: a product whose Security Feed names a company changed is judged like the shared product again. Windows Server, SQL Server and Linux on servers are left to Version match, so inference adds nothing there; on a laptop it still infers. Chrome and Edge are counted once per machine, at the newest version.

    Settings that were lost: exact_on and one_copy. Those are the only two. Everything else is looked up by product, so a company copy already read it correctly. That includes the version table, COM-2737's feed name → release line rules, decisions and catalogue entries.

    Fix: when the map is read, the company's copy is laid over the shared product. The copy's own vendor, name, edition and feed names win; every other setting comes from the shared product. Copies already in the database are fixed by this alone, so nothing needs doing on production after release.

    Tests: a new integration file covers the Done-when cases. A copy made by setting feed names adds no finding on a server and still does on a laptop. A copy made by the Software move of a one-copy product keeps only the newest listing. An existing copy needs nothing re-saved. All four fail on main and pass on the branch. Unit suite: 6593 passed. Inference, preview, feed names, move, catalogue and benchmark integration files: 55 passed.
- id: 01MAVTHYPC59616F307D2E47FM
  author: Steve Vine
  at: 2026-12-27T13:20:34.507746Z
  text: |-
    Pre-UAT on staging 25d06520a (deploy, smoke check and Browser smoke green), E2E Test Company — **Passed as far as staging allows**.
    - PR #2729 merged (25d06520a, independent). Only two settings were lost by a company copy: "leave servers to Version match" (exact_on) and "one copy per machine" (one_copy); the copy now takes every setting it doesn't set itself from the shared product, read at the time — copies already stored are fixed with nothing re-saved.
    - Benchmark 217 cases, no breaks. Preview: Chrome counted once per machine (27 machines, one version listed each, about one finding per Chrome advisory per machine); no Windows Server/SQL Server/Linux findings on E2E's two servers.
    - Couldn't check on staging: E2E has no company copy of Windows Server. After release: Moneypenny's preview should show no Windows Server findings on servers and Chrome/Edge once per machine.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found 27 Dec 2026** while investigating COM-2737 (point 2): why Moneypenny's inferred-findings preview counts Windows Server on servers at all (198,114 Possible on 48 servers).

**Cause.**
- The shared software map leaves some products on servers to Microsoft's / the distributions' exact build check (Version match, ADR 0188): `exact_on = ["server"]` on Windows Server, SQL Server and the Linux distributions. Inference then adds nothing for those products on servers.
- Some products also count one copy per machine (`one_copy`, COM-2700: Chrome, Edge).
- A **company's own copy** of a product is built without either setting and replaces the shared product entirely. Two things make such a copy: setting a company's Security Feed names (COM-2729), and the Software move when it adds a feed name.
- Moneypenny's Windows Server is such a copy, so inference judges Windows Server on every server. Its Chrome and Edge copies lost `one_copy` the same way.

**Fix.** A company's own copy keeps the shared product's settings it doesn't itself set — at least `exact_on` and `one_copy` (check for any other per-product setting lost the same way). No migration and no API change expected.

**Not in scope (Steve decides):** recording Version match as *coverage* of the OS on the servers it actually judged, instead of the product-wide `exact_on` setting.

**Done when**
- A test: a company copy of a product with `exact_on = ["server"]` and its own feed names adds no inferred finding on a server, and still does on a laptop; a company copy of a `one_copy` product still counts one copy per machine.
- After release, Moneypenny's preview shows no Windows Server findings on servers (left to Version match), and Chrome/Edge counted once per machine.
- The software benchmark still passes. Note in the PR whether it's independent.