---
id: 01M8T8VMSEWY30PA02MN3T9M9F
created: 2026-12-02T02:20:39.598887Z
updated: 2026-12-02T02:20:44.837217Z
type: task
title: After Reset password, Admin ▸ Users shows "Must choose a new password" straight away, and the staging tunnel notes say which routes are still waiting on the Cloudflare change
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2364
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Independent** (screen + docs, no migration). Found in sprint 136's pre-UAT on staging (958a8994e), 2 Dec.

## What happens
1. **COM-2222:** after **Admin ▸ Users ▸ Reset password ▸ Done**, the person's row doesn't show "Must choose a new password" until the page is reloaded (seen twice, over 4 seconds). After **Create user** it appears at once. Screenshot: ~/compass-uat/sprint-136/COM-2222/COM-2222-11-after-reset-list-not-updated.png
2. **COM-2353:** `scripts/infra/README.md` ▸ *Staging's Cloudflare Tunnel* shows the new routes (agent.citops.net and compass-mcp.citops.net straight to the frontend) as if they were already live. They aren't: the route change is Steve's, in the Cloudflare dashboard, and the tunnel still sends both to Traefik (`localhost:80`).

## What should happen
1. Reset password refreshes the Users list when it finishes, as Create user does, so the mark shows at once.
2. The README says plainly what's live today (both hostnames → `localhost:80`, Traefik) and what's waiting for Steve (→ `10.43.56.56:80`), with the undo.

**Done when:** a vitest covers the list refreshing after a reset; on staging the mark appears without a reload; the README reads correctly.