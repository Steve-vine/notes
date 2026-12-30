---
id: 01MAY02XCZZXH9QRW1CYDZ9HXP
created: 2026-12-28T09:35:41.983564Z
updated: 2026-12-30T18:37:19.142531Z
type: task
title: Join a server to its device by hand when Compass can't tell they're the same machine
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2756
sprint: st5307n
assignee: steve
label:
- feature
priority: low
task_status: active
---
**Why:** COM-2682 (v0.66.0) removed "Link device" and "Change device" from technology assets. Compass now joins a server to its device record (Intune, Entra, Automox and so on) only by itself when it's certain the identity matches, or offers "Same asset?" for a person to confirm when it's likely. A machine that fits neither case can't be joined at all. Examples: a renamed machine, or a device that reports a different name from the directory. Its device sources and findings then sit apart from the server. Nothing like this has been seen on production yet; this closes the gap before it matters.

On the chain (API and screen change); a build task for Claude.

**Done when**
- On a technology asset that is a server, an Inventory admin can choose "Join a device…", pick a device that isn't already joined to another asset, and confirm.
- The device's sources, "Seen by", coverage and findings then show on the asset, the same as an automatic join.
- The join is recorded in the activity log as made by that person, and "Kept apart" (Link again) still works.
- A joined device can be split off again ("Not the same machine"), which keeps them apart from then on.
- Polaris can do the same, with a preview first.
- Logged 28 Dec 2026 at Steve's request, from the sprint 144 finish review.