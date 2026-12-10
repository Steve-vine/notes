---
id: 01M9GYW4TEPGBPK36TVB7A7MWQ
created: 2026-12-10T21:48:42.190101Z
updated: 2026-12-10T23:50:28.706304Z
type: task
title: 'Fill Specification''s gaps: a domain server''s IP from DNS, an Azure VM''s public IP, a linked Entra device''s join/managed/compliant, and feed slots for OS, state and last seen'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2527
sprint: sb9n123
comments:
- id: 01M9H2YE1WTAJ7385YAJDXV123
  author: Steve Vine
  at: 2026-12-10T22:59:51.484421Z
  text: |-
    PR #2519 opened (10 Dec ~23:25 GMT), auto-merge on. It's on the chain: migration 1026 adds the directory card's DNS note, plus API fields. COM-2526 (#2518) is already merged.
    - DNS: each directory server read looks up every server's full name, asking the AD connection's own domain controllers. Answers become IP addresses on the asset from "Active Directory: <server>", Internal/Public by range, faded after 30 days unseen like any source.
      - A name that doesn't resolve gives no address.
      - If DNS can't be reached, the read still succeeds and the directory servers card says "Couldn't look up addresses in DNS: …"; the next good read clears it.
      - Limits: 2 s per name, 60 s per read.
    - Azure: a VM's public IP addresses, and load balancers' and application gateways' public front ends, are now read and shown as Public "from Azure".
    - Entra device: the asset shows Join type (Entra joined / Hybrid joined / Registered), Managed and Compliant. Polaris's asset read carries them.
    - Collection feeds into Inventory gain optional slots for operating system, OS version, state, last seen and full name. The preview shows them, and Specification fills "from <integration>". Configuration only; the no-service-names test is green.
    - Production prerequisites:
      1. Port 53 (UDP and TCP) from the worker to the domain controllers, as for LDAP. Until then the card says DNS couldn't be reached and nothing else changes.
      2. Microsoft.Network/publicIPAddresses/read on each Azure subscription. Reader has it; the custom Compass Discovery role needs updating from the regenerated JSON.
    - Checks: ruff, mypy, unit 5,591 passed, integration 120 passed (11 files), tsc/eslint/prettier, vitest passed. ADRs 0099 and 0147 amended.
    On staging, DNS and Azure public IPs need a real domain and subscription, so expect "Couldn't check" for those in pre-UAT.
- id: 01M9H5V3BKDV1PZQQFP3NC49G5
  author: Steve Vine
  at: 2026-12-10T23:50:27.954838Z
  text: |-
    Pre-UAT on staging 1d425355a (Browser smoke green), E2E Test Company, 10 Dec ~23:50 GMT. Partly PASSED; the rest Couldn't check.
    - PASSED, Done when 4: I linked the Entra device mpwxnet2 to the E2E asset AST-64 (through Polaris). Its Entra ID device panel shows Edition Pro, Join type "Entra joined", Managed "Yes", Compliant "Yes" and Last signed in.
    - PASSED, Done when 6: Polaris's technology asset read carries join_type, managed and compliant.
    - PASSED in part, Done when 5: an Inventory feed now offers the Full name, Operating system, OS version, State and Last seen slots (Polaris's list of feed slots).
    - Couldn't check:
      - Done when 1–3 (an address from the domain's DNS, DNS unreachable, Azure public IPs): E2E has no directory or Azure connection.
      - A live Inventory feed filling the Specification: E2E has none, and setting one up needs a person's approval. Integration tests cover this.
    - What Steve should look at on production:
      1. After the release, a domain server with no agent (e.g. mpwxdc01) shows its IP "from Active Directory". This needs the worker to reach the domain controllers on port 53, UDP and TCP.
      2. An Azure VM with a public IP shows it as Public "from Azure". This needs Microsoft.Network/publicIPAddresses/read in the custom Compass Discovery role (docs/azure/compass-discovery-role.json); Reader already has it.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Companion to COM-2526** (the standard Specification). Asked by Steve on 10 Dec 2026: integrations "would add additional information and fill in the gaps. Information like full name, IP address, last connected, last seen". These four changes fill rows that would otherwise read *Not known*.

## 1. A domain-joined server's IP address, from the domain's DNS
- **Today:** a computer account holds no address, so a server only Active Directory sees has no IP. On production that's ELM and the 70 servers awaiting a decision.
- **Behaviour:**
  - On each directory server read, Compass looks up each server's full name (`dns_name`) in the domain's DNS.
  - It asks the AD connection's own domain controllers as DNS servers, the same ones it already reaches over LDAP/Kerberos, so no new network path is needed. Port 53 must be open to the DCs; on production that's via the networkAddon, as for LDAP.
  - Each address answered becomes a discovered IP on the asset: source "Active Directory: <name>", last seen = the read, labelled Internal/Public by range.
  - This follows the existing rules (`core/discovery/addresses.py` `fill()`): never touch a person's entry, never remove, fade after 30 days unseen.
  - The resource's facts gain `ip_addresses` (label "IP addresses, from the domain's DNS").
  - A name that doesn't resolve is simply no address, never an error. If DNS can't be reached at all, the read still succeeds, with a one-line note on the directory servers card ("Couldn't look up addresses in DNS: <reason>").
- A change of address shows on the asset as the new address with the old one fading, as other sources do.

## 2. An Azure VM's public IP address
- **Today:** the Azure reader records only `public_address` = yes/no and reads private IPs only (`core/discovery/azure/compute.py:55–83`).
- **Behaviour:**
  - Read the public IP resource's address for each NIC IP configuration.
  - Add it to `ip_addresses` so `addresses.fill()` records it as Public.
  - Do the same for Azure load balancers' and application gateways' front-end public IPs. An address that's a hostname is left as a fact, as now.
- This needs `Microsoft.Network/publicIPAddresses/read`, which Reader already has. Check that the production subscription's grant is Reader or the network read role.

## 3. A linked Entra device's join type, managed and compliant
- **Today:** Compass already holds these on the directory device (`DirectoryDevice.trust_type`, `is_managed`, `is_compliant`), but `ContainerEntraDeviceOut` (`api/v1/schemas.py:11895`) doesn't expose them.
- **Behaviour:** the asset's Entra device shows Join type (Entra joined / Hybrid joined / Registered), Managed (Yes/No) and Compliant (Yes/No/Not known), plus Last signed in as now. Polaris's asset read carries the same.

## 4. Collection feeds into Inventory: slots for OS, state and last seen
- **Today:** an Inventory feed can fill only id, name, kind, category, created, facts, form, make, model, serial_number, ip_addresses and status (`core/feeds/areas.py:216–260`).
- **Behaviour:** add general, optional slots:
  - `operating_system` and `os_version`
  - `state` (free text, e.g. Running / Stopped)
  - `last_seen` (date-time: when the service itself last saw it, e.g. last check-in)
  - `full_name` (DNS name / host name)
- Each fills its Specification row with "from <integration name>". The feed preview shows the new slots as it shows the others (COM-2517).
- **Configuration only: no service names or per-service mapping** (ADR 0147 §9; the COM-1696 test must stay green).

## Done when
- [ ] Staging: a domain-joined server with no agent (e.g. one of mpwxdc01/02 or an AD-only staging server) shows its IP "from Active Directory", and Specification's IP row fills. An unresolvable name leaves no address and no error.
- [ ] With DNS unreachable (e.g. in a test), the directory read still succeeds and the card says addresses couldn't be looked up.
- [ ] An Azure VM with a public IP shows it as Public "from Azure", alongside its private IP(s). An Azure load balancer with a public front end shows its address.
- [ ] A technology asset with a linked Entra device shows Join type, Managed and Compliant.
- [ ] A Collection feed into Inventory can map OS, OS version, state, last seen and full name. The preview shows them, and the asset's Specification fills from them with the integration's name.
- [ ] Polaris's technology asset read includes the new values.

## Notes
- **On the chain:** API changes (Entra device fields, feed slots) and possibly a migration if new IP or source columns are needed (likely not; `ContainerIpAddress.source` is text). Stack on COM-2526.
- DNS: use `dnspython` (already in the image? check) with the connection's DCs as nameservers, a short timeout (e.g. 2 s per name), and a bounded total per read. Run on the general lane as part of the existing directory server read. Mind COM-2507's lane-sharing.
- Don't add DNS to AD sign-in or Access sync; this is for server discovery only.