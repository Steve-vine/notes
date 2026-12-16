---
id: 01M9XYM6YP68BSKQYD5YMKWSET
created: 2026-12-15T22:54:29.84645Z
updated: 2026-12-16T02:32:09.346997Z
type: task
title: 'Technology asset with several instances: Software, Vulnerabilities, Configuration and Patching tabs get an Instance column and filter, and a Source filter (e.g. vulnerabilities on one EC2 instance)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2575
sprint: szastez
blocked_by:
- 01M9XXNTPWG167DYNQ2TY9V3VV
- 01M9XYBDZYJ864D7X79RQPV4D3
comments:
- id: 01M9Y909TMWXX2V7PAREX4AFTA
  author: Steve Vine
  at: 2026-12-16T01:55:51.764368Z
  text: |-
    Done — merged in PR #2566. Going to staging with the rest of the sprint.

    What people see on a technology asset with more than one live machine (e.g. AST-183 Twingate Connectors):
    - **Vulnerabilities tab:**
      - an **Instance** column: "tgc-connector (AWS · eu-west-2 · Production)", or "3 instances" with each on hover, or Whole system for one tied to no single machine;
      - **Instance** and **Cloud / platform** filters, with counts. Gone machines are listed only while something is still on them, marked Gone;
      - the filters also drive the views and their counts, and "Open in Vulnerabilities →" carries them to the register.
    - **Software tab:** a **Found on** column, with **Instance** and **Source** filters. Software someone typed reads Whole system. Software not yet in the Software register reads Not known, because discovery doesn't say which machine for those yet.
    - **Configuration and Patching** already name the server (Server column / view since COM-2571).
    - **Polaris:** its list of vulnerabilities takes a machine (name, name with where, or "whole system") and a platform, and says each vulnerability's machines. A name two machines share gets the choices back.
    - An asset with one machine looks exactly as before.

    How the machine is found: Compass reads which machine each vulnerability is on from what its sources reported, and doesn't store it. It tries the cloud's own id, then an address, then a name or host name, but a name counts only where just one machine answers to it. Nothing in it knows a particular service.

    **Logged separately (COM-2576, To do, this sprint):** Version match never closes a vulnerability found on a server that has since gone. A replaced connector's vulnerabilities therefore stay open, which is likely VUL-5321.

    Checks:
    - new integration tests: same-named instances in two regions, Azure and AWS, a gone instance, findings by cloud id, address, DNS name, the Version-match id, an unknown host, an ambiguous name, a hand record, a moved finding, and Polaris's filter and refusal;
    - a new front-end page test for both tabs;
    - backend unit suite and the related vulnerability and Polaris suites pass;
    - full CI green, after one rerun of an unrelated flaky test.
- id: 01M9YB2RC2HWSTXK9R0Z4XEV30
  author: Steve Vine
  at: 2026-12-16T02:32:09.346713Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company): **Couldn't check the several-machine view; single-machine Passed.**
    - Single machine unchanged: on srv-rig-ubuntu (AST-69), Vulnerabilities has no Instance column or filter (Ref · Title · Severity · Kind · Sources · State · Owner · First seen · Fix by), and Software has no Found on column or Instance / Source filters.
    - **Couldn't check:** the Instance column and filters, Cloud / platform, Found on, and Polaris's instance filter on a real asset. No E2E asset has more than one live machine (see COM-2574). The page test and the integration tests cover them.
    - Look on production after release: AST-183 ▸ Vulnerabilities. Filter to one AWS connector, then to AWS, then to an Azure VM; each machine's count should be at most the total. Then check Software ▸ Found on. You'll still see vulnerabilities on the gone connectors, marked Gone, until COM-2576 is fixed.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing Technology Assets, 15 Dec 2026: "for the lists on the other tabs like software and vulnerabilities, add columns and filters for the individual assets and sources, e.g. allow Vulnerabilities to be filtered by EC2 instance or cloud." Follows COM-2574, which gives a several-instance asset one panel per live instance on Overview.

## What's wrong
On an asset made of several machines (AST-183 Twingate Connectors: 9 live instances, 7 AWS and 2 Azure), the list tabs treat it as one machine. You can't tell **which instance** has a vulnerability or a piece of software, or narrow the list to one.

What production holds today (VUL-5321, linux-image-aws, critical):
- One vulnerability on the asset stands for the problem on **many** instances. The AWS sighting lists them as locations: "EC2 instance i-0217f41078e824ffe linux-image-aws 6.14.0" and 13 more. So the data to say which instance exists, but only as text in the sighting.
- The **Version match** sighting says only "Twingate Connectors" and "targets: 5", not which instances' software matched.
- Software found on the asset shows one "version found" line per entry, not per instance.

## What people see
These additions show only on an asset with **more than one instance**. A single-machine asset's tabs look as now.

### Vulnerabilities tab (COM-2572)
- **Instance column:** where the vulnerability is seen, e.g. "tgc-envproductionukpri…zone-a (AWS · eu-west-2)", or "3 instances" with the names on hover.
- **Instance filter:** each live instance by name and where (two same-named ones read apart by their network or region), plus **Whole system** for findings tied to no one machine.
- **Source filter:** AWS, Azure, Version match, Nessus, Pen test, Collection feeds… (as on the register), with counts.
- **Cloud / platform filter:** AWS, Azure, Server agent, so "everything on the AWS instances" is one click.
- Counts in the views follow the filters. A row still opens the vulnerability, and the vulnerability page lists the instances each source saw it on.
- **Open in Vulnerabilities →** carries the filters across.

### Software tab (COM-2570)
- **Found on column:** the instances it was found on, with the version on each where they differ ("26.04 on 7, 24.04 on 2").
- **Instance** and **Source** filters (Server agent, AWS Systems Manager, Azure, Entered by hand). Software typed by hand reads "Whole system".
- A row can expand to one line per instance and version.

### Configuration and Patching tabs (COM-2571)
- Where more than one server agent reports under the asset, a **Server** column and filter, the same way.

## Where the instance comes from
A finding or a piece of software belongs to an instance when the source names one of the asset's attached machines by an identifier Compass already holds for it: its resource ID (an EC2 instance ID, an Azure VM ID), its name, its host name or one of its IP addresses. This is matched generally, against what every attached record holds, not per service (ADR 0147 §9).
- **Compass's own sources** (Version match, server agent checks) record the instance directly, because they know which machine's software or reading they used.
- A sighting that names no machine, or one not attached, is **Whole system**.
- A gone instance's findings show under its name with "Gone" while they're open, and drop out of the filter once nothing open refers to it.

## Done when
- [ ] On production, AST-183's Vulnerabilities tab filtered to one live AWS instance shows only that instance's findings. Filtering to AWS shows the AWS ones. Filtering to an Azure VM shows the Azure ones (or none).
- [ ] The instance counts add up: each instance's figure is at most the asset's total, and Whole system takes the rest.
- [ ] The Software tab shows which instances each entry was found on, and filters by instance and source.
- [ ] A single-instance asset shows no Instance column or filter.
- [ ] Filters are kept in the address and survive a reload. Polaris's vulnerabilities tool accepts an instance and returns it per finding.
- [ ] Tests: an EC2 instance ID in a location, an IP, a name, an unknown location (Whole system), a gone instance, two same-named instances; and the hard-rule test (no service names in the matching).

## Notes
- **On the chain**: it needs the instance stored per sighting / per match (or worked out when read) and an instance filter on the vulnerabilities and software reads.
- Stacks on **COM-2572** (the Vulnerabilities list tab), **COM-2571** and **COM-2574** (instances as a concept on the page). Build after them.
- Worth checking while here: VUL-5321's AWS sightings all name instances that were replaced on 11–13 Dec. AWS stopped reporting it on 13 Dec, but Version match still did (linux-tools-common 6.8.0, 5 targets), which may be matching **gone instances'** software. If so, software from a gone instance should stop counting, so a replaced machine's findings can close. If that's what's happening, log it as its own bug.
- Code: `core/vulnerabilities/` (sightings' `locations`), the Version match matcher, `core/discovery/software_view.py` and the found-software lines (`foundLine` in `inventory/SoftwareTab.tsx`), `api/v1/vulnerability_systems.py`, the register's filters in `vulnerabilities/RegisterTab.tsx`.
