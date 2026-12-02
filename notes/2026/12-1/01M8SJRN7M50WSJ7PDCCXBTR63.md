---
id: 01M8SJRN7M50WSJ7PDCCXBTR63
created: 2026-12-01T19:54:33.076433Z
updated: 2026-12-02T02:19:36.045877Z
type: task
title: Staging's server agent checks each server's real address, as production does
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2353
sprint: s5b5ggc
comments:
- id: 01M8SZ319JCJ9H1R9Q1AGQK2DX
  author: Steve Vine
  at: 2026-12-01T23:29:56.013993Z
  text: |-
    Merged: PR #2360 (ec96c078b on main). Documentation and diagnosis. The route change itself needs Steve, because staging's tunnel routes live in the Cloudflare dashboard, which the build had no access to. Nothing on staging was changed.

    What's now written down:
    - `scripts/infra/README.md` has a new section, *Staging's Cloudflare Tunnel*. The tunnel runs on the g5 host as a system service, with its routes set in the Cloudflare dashboard. Today `agent.citops.net` and `compass-mcp.citops.net` both go to `localhost:80`, which is Traefik, so every server is recorded as `10.42.0.1` (confirmed in staging's database, mpwxautomate included).
    - It says `agent.citops.net` should go straight to Compass's front end (`http://10.43.56.56:80`, its cluster IP, because the host can't look up in-cluster names), as production's does.
    - The `10.42.0.0/24` allowed address is documented as being for the two in-cluster test servers only. It can't let a tunnelled server in once the route goes direct, so it was left in place.
    - The production guide now explains why the agent route must skip Traefik. It no longer claims Compass's own address check was proven on staging (it was first proven in production on 30 Nov). It also adds a check to run after any route change: a joining server shows a public address, never 10.x.

    Proven from g5, sending requests to the front end exactly as the tunnel would: a listed address (194.73.43.203) is let in, an unlisted one (8.8.8.8) is refused, and a listed address written in front of an unlisted real one is still refused.

    **Steve to do (staging, Cloudflare ▸ Zero Trust ▸ Networks ▸ Tunnels ▸ the g5 tunnel ▸ Public hostnames; undo = set back to `localhost:80`):**
    1. `agent.citops.net` → Service HTTP, URL `10.43.56.56:80`, Host Header empty.
    2. `compass-mcp.citops.net` → the same (this is for COM-2355).
    3. End-to-end check: a server whose address is on staging's Cloudflare list reports in and shows its real address, not 10.x. Remove its range from Allowed addresses briefly and it's refused; then put it back.

    Staging has no Windows test server now that mpwxautomate reports to production.
- id: 01M8T8SPQD8CZCBC8DZX3QRSAT
  author: Steve Vine
  at: 2026-12-02T02:19:36.045543Z
  text: |-
    Pre-UAT: **Couldn't check.** It needs Steve's Cloudflare route change first, and that hasn't happened yet. The staging tunnel's own log on g5, to its last entry (00:00 2 Dec), still sends traffic to `http://localhost:80`, which is Traefik. So a server reporting through agent.citops.net would still be recorded as 10.42.0.1.

    What I could check now: the written guidance reads correctly. scripts/infra/README.md → "Staging's Cloudflare Tunnel" explains why the agent route must skip Traefik. The production guide no longer claims Compass's own address check was proven on staging, and it adds the check to run after any route change ("a public address, never 10.x"). One nit: the README's table states the new routes (`http://10.43.56.56:80`) as if they were already live. They aren't yet.

    **Steve to do** (Cloudflare ▸ Zero Trust ▸ Networks ▸ Tunnels ▸ the g5 tunnel ▸ Public hostnames; to undo, set back to `localhost:80`):
    1. `agent.citops.net` → Service HTTP, URL `10.43.56.56:80`, Host Header empty.
    2. `compass-mcp.citops.net` → the same (this one is for COM-2355).
    3. Check: a server whose address is on staging's Cloudflare list reports in and shows its real public address, not 10.x. Remove its range from Allowed addresses briefly and it's refused; then put the range back. Staging has no Windows test server now that mpwxautomate reports to production, so this needs one of the Linux test servers reaching through the tunnel, or a new Windows server.

    Nothing was changed on staging or in Cloudflare.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (staging configuration and the production guide; no migration, no API change). Found 30 Nov while publishing production's agent door (COM-2256 session).

## What's wrong
The server agent only accepts servers whose public address is on Admin ▸ Integrations ▸ Core ▸ Server agent ▸ Allowed addresses. On staging, that check has never really been exercised:
- `agent.citops.net` reaches Compass through Cloudflare, then Traefik. Traefik doesn't trust the forwarded address, so it replaces each server's real address with an internal one. Every server on staging, including mpwxautomate, is recorded as coming from `10.42.0.1`.
- They're accepted only because staging's list includes `10.42.0.0/24` (added for the in-cluster test servers, COM-2208). The Wrexham BT/CW entries have never been what let a server in.
- So on staging, Cloudflare's block rule is the only real gate, and the production guide's "proven on staging" covers the route and the rule but not Compass's own check.

Production is right since 30 Nov: its tunnel goes straight to the frontend (`compass-frontend.compass-prod.svc.cluster.local:80`), and mpwxautomate joined recorded as `194.73.43.203`, its real address.

## What changes
- **Staging's route:** the Cloudflare Tunnel's public hostname `agent.citops.net` goes straight to Compass's frontend Service, as production's does, instead of through Traefik. (The chart's own `agent.ingress` for staging then isn't needed for the tunnel.)
- **The internal range:** the in-cluster test servers (srv-rig-ubuntu, srv-rig-rocky) are given a way to report that doesn't need `10.42.0.0/24` on the allowed list, or the range is kept but documented as covering only them, so a server reaching through the tunnel is judged by its real address.
- **The production guide** (`scripts/infra/production/README.md`) says why the tunnel must go straight to the frontend and not through Traefik, and stops claiming the address check was proven on staging.
- staging's Windows test server: mpwxautomate now reports to production (one osquery per server), so staging needs another Windows server for the agent if it's still wanted.

**Done when:** on staging, a server reporting through `agent.citops.net` is recorded with its real public address; a server whose address isn't listed is refused even though Cloudflare let it through (tested by removing its range briefly); the guide reads correctly.