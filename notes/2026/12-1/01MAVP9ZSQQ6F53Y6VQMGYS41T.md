---
id: 01MAVP9ZSQQ6F53Y6VQMGYS41T
created: 2026-12-27T12:06:19.191777Z
updated: 2026-12-27T12:06:28.55519Z
type: task
title: A company's own copy of a product keeps the shared product's server and one-copy settings
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2739
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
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