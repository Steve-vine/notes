---
id: 01M8SJRN7M50WSJ7PDCCXBTR63
created: 2026-12-01T19:54:33.076433Z
updated: 2026-12-01T20:54:46.473388Z
type: task
title: Staging's server agent checks each server's real address, as production does
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2353
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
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