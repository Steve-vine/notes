---
id: 01M9GYVHQABW4VYVFMRWXEAC6Z
created: 2026-12-10T21:48:22.634073Z
updated: 2026-12-10T21:49:14.194537Z
type: task
title: A standard Specification for every technology asset — System, Application and Datastore — filled from every source that sees it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2526
sprint: sb9n123
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Asked by Steve, 10 Dec 2026, testing production:** "What I'd like is a standard layout for every Technology asset type (System, Application and Datastore). Different integrations like AD, Azure and the agent would add additional information and fill in the gaps. Information like full name, IP address, last connected, last seen etc. should also be included."

**Why:** today Specification shows the agent's read for a server that reports through the agent, and only what was typed in for anything else. ELM (AST-55, production) shows just its IP. Everything Active Directory, Azure, AWS, Google Cloud, Entra or a feed read is a click away on History ▸ Seen by ▸ the source's name.

## What Steve sees

**Every kind starts with the same Identity and presence block:**
- **Full name / web address:** the directory's full name, the agent's host name, or a web app's / Cloud Run's / function's address.
- **IP addresses:** the asset's own list as today (Internal/Public, source, last seen, Also on).
- **State:** Running / Stopped / Deallocated, from the cloud.
- **Last seen:** the most recent sighting by any source. Beneath it, one line per source with that source's own time and word. For example:
  - "Azure · seen 10 Dec"
  - "Active Directory · signed in about 3 Dec" (approximate, as now)
  - "Server agent · read 10 Dec 20:14"
  - "Entra ID · signed in 9 Dec"
  - "Gone since …" and "No longer read" stay as Seen by shows them.
- **First seen / created:** the cloud's created date, the domain join date (computer account created), or when Compass first saw it.
- **Where:** hosting, region, cloud account / subscription / project, and where it sits in the directory (the OU path).

**Then a section for its kind**, four tiles and a list:

- **System** (servers, VMs, scale sets, clusters):
  - Tiles: Operating system (with its support, as now), Processor, Memory, Size (the cloud's machine size).
  - List: OS version and build, Form, Make, Model, Serial number, What it runs (SQL Server, Hyper-V host, Exchange, cluster node, domain controller), Domain account (Enabled / Disabled), Last started, OS installed, Entra device (as the Entra section now, at the foot), and Kubernetes version and nodes for a cluster.
- **Application** (web apps, function apps, Lambda, container apps, Cloud Run, App Engine):
  - Tiles: Runtime, State, Web address, Reachable from (Internet / internal only).
  - List: Platform, HTTPS only, Minimum TLS, Scales from–to, Images, Last changed.
- **Datastore** (SQL / PostgreSQL / MySQL / RDS / Cloud SQL, Cosmos, storage accounts, buckets, DynamoDB, EFS, Firestore, Spanner, BigQuery):
  - Tiles: Engine and version (with its support where known), Tier / size, Storage, Reachable from.
  - List: Encrypted, Backups (kept for, geo-redundant, point-in-time), High availability / zone-redundant, Replica of, Deletion protection, Regions.

## Rules

- **The rows are always the same for a kind.** A row nothing fills reads *Not known* (dimmed), so the layout never changes shape and the gaps show. A row that can't apply (Kubernetes on a non-cluster, Make/Model/Serial on a virtual or not-applicable form, as `useShowsHardware` decides today) is left out rather than shown as Not known.
- **Precedence:** what a person entered → server agent → cloud (AWS / Azure / Google) → Active Directory → Entra ID → Collection feed. Each value carries a small dimmed "from Azure" / "from the agent" / "from Active Directory" / "entered". Hovering a value shows the other sources' values where they differ.
- Make, model, serial number and form keep today's Update / Discard (waiting values are settled from Needs attention, not repeated here).
- An asset seen by several resources of one source (e.g. two agent servers beneath it, as today's `several`) keeps one block per resource for the System tiles.
- **History ▸ Seen by is unchanged.** It keeps every fact each source read. Specification shows the rows above.
- The same panel shows in the owner's portal view of the asset.

## Done when

- [ ] An AD-only server (ELM-like) shows Full name, OS + support, OS version/build, What it runs, Domain account, Last seen with the Active Directory line, Joined the domain, Where (OU), and its entered IP, each value with its source. CPU/Memory/Size read Not known.
- [ ] An agent server also in AD shows the agent's tiles, plus the directory's Domain account / OU / last domain sign-in, and both lines under Last seen.
- [ ] An Azure VM shows Size, State, OS (guest-reported), private IPs from Azure, created date and region; an EC2 instance likewise with its public IP.
- [ ] An Azure web app (Application) shows Runtime, State, Web address, Reachable from, HTTPS only, Min TLS. A Lambda function shows Runtime and Last changed.
- [ ] An Azure SQL database / RDS instance (Datastore) shows Engine and version, Tier, Storage, Encrypted, Backups, HA, Reachable from.
- [ ] An asset entered by hand with no sources shows the standard rows as Not known, with its entered values marked "entered".
- [ ] Entered values win over every source. A source that disagrees shows on hover; make/model/serial/form still wait for Update / Discard.
- [ ] Same layout in the asset's portal page.
- [ ] Screen conventions hold (tiles, FieldRow alignment); phone layout stacks the tiles 2 × 2.

## Notes for the build

- Today: `SpecificationCard` / `ServerSpecification` in `app/frontend/src/inventory/TechnologyOverview.tsx:112–284`; agent facts matched by label in `reported.ts`; facts reach the API as `{label, value}` via `review.details()` (`core/discovery/review.py:552`, `_FACT_LABELS`).
- Suggest the backend gives the asset a **`specification`** read: per row a value, its source and the other sources' values. This stops the page matching on display labels, and gives Polaris's `inventory_get_technology_asset` the same rows. It is an API change, so the task is **on the chain**.
- Fact keys per source (mapping table, from the 10 Dec survey):
  - AD `directory.server`: `dns_name`, `operating_system`, `os_version`, `location`, `last_signed_in`, `enabled`, `runs`, `physical`, `created_at`.
  - Entra-merged servers: `entra_join` / `entra_managed` / `entra_compliant` / `entra_last_signed_in`.
  - Agent: `agent_*` (`server_agent/inventory.py:217–269`).
  - Azure VM: `instance_type`, `state`, `os_reported_*`, `ip_addresses`, `launched_at`.
  - Web / function: `runtime`, `state`, `address`, `https_only`, `min_tls`, `public_endpoint`.
  - SQL / flexible / RDS / Cloud SQL: `engine_name`, `engine_version`, `tier` / `instance_class` / `service_objective`, `storage_gb` / `max_size_gb`, `encrypted`, `backup_*`, `zone_redundant` / `multi_az` / `high_availability`, `replica_of`, `deletion_protection`, `public_endpoint` / `publicly_accessible`.
  - Resource columns: `resource_created_at`, `first_seen_at`, `last_seen_at`, `gone_at`, `region`, `account_ref`.
- Collection feeds: rows fill only from the feed's general slots (form/make/model/serial/ip_addresses, plus the new slots in the companion task). **No per-service mapping** (ADR 0147 §9 / COM-1696).
- **Coordinate with COM-2524** (Entra servers → technology assets, in flight on the chain) and sprint 140's Devices code (`entraDevice.ts`, EntraDeviceCard).
- The companion task fills the gaps that leave rows Not known: an AD server's IP from DNS, an Azure VM's public IP, an Entra device's join/managed/compliant, and feed slots for OS/state/last seen.