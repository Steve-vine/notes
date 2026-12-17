---
id: 01M9ZY2PVAN4AYKYC9YPPFA9AW
created: 2026-12-16T17:23:28.411731Z
updated: 2026-12-17T03:02:04.823095Z
type: task
title: 'Several-instance asset Overview (e.g. Twingate Connectors): Specification lists what varies across the machines, one per line; no Entra ID device section; Processor and Memory filled from the cloud size'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2580
sprint: szastez
comments:
- id: 01MA0HJSYADS1HQ0XKE281DZV4
  author: Steve Vine
  at: 2026-12-16T23:04:15.561729Z
  text: |-
    Done — merged in PR #2573 (d42832a88).

    What people now see:
    - An asset of several machines (like AST-183) shows its Specification as lists, with nothing comma-joined:
      - Instances: how many, one line per source with where (e.g. "7 AWS (eu-west-2 · Production)", then "2 Azure (uksouth · CSP SoftCat)").
      - Operating system, Size, Processor / memory, Public address and Last seen: each value on its own line with how many machines have it, most common first. A value they all share reads once, e.g. "t3.medium (all 7)".
      - Machines that are gone are never counted.
    - No Entra ID device / Link device on an asset of several machines. A device already linked still shows, read-only, with Unlink.
    - Processor and Memory for cloud machines, on one server or several: they now come from the machine's size as the cloud publishes it, e.g. "2 vCPU (arm64)" and "8 GB", noting the size. Where the server agent reads its own, the agent's figure comes first and the size's shows on hover. Without the permission they read Not known, and the connection's last run says which permission is missing.
    - Polaris answers with the same counts.
    - An asset with one machine reads as before.

    No migration and no change to the API.

    Checks:
    - Back end: lint, format and type checks clean. Unit suite: 5,867 passed. Discovery and Specification integration tests: 126 passed. New tests cover each cloud's size lookup, a refused permission leaving Not known and naming it, and agent-first precedence.
    - Front end: type check, lint and format clean. Specification tests cover the lists and counts, gone machines left out, the single-machine case, and the Entra ID section on several machines. Full suite green apart from known timing flakes.
    - All PR checks were green before merge.

    Steve, these permissions need granting before Processor and Memory fill in:
    - AWS: ec2:DescribeInstanceTypes (in the shipped policy, role and user templates; update the stack or policy on each account).
    - Azure: Microsoft.Compute/locations/vmSizes/read. The built-in Reader role already has it; only a custom role needs updating, from docs/azure/compass-discovery-role.json.
    - Google Cloud: compute.machineTypes.get (in docs/gcp/compass-discovery-role.yaml and compass-organisation-role.yaml).
    Values appear after the next discovery run on each connection.

    For pre-UAT: E2E Test Company has no asset of several machines. The several-machine lists are best checked on production AST-183 after release. On staging, a single cloud VM should show Processor and Memory "from its size" once the permission is in place and a run has happened.
- id: 01MA0Z68RQ3R6ESZQJWMERWDVC
  author: Steve Vine
  at: 2026-12-17T03:02:04.822893Z
  text: |-
    Pre-UAT (staging fffb4e7a8, 17 Dec, E2E Test Company): **Couldn't check**.

    - **Why:** E2E Test Company has no asset of several machines and no cloud discovery, so neither the per-value lists nor cloud-size processor and memory can show there.
    - **For you on production after release:**
      1. An asset of several machines (e.g. Twingate Connectors or AST-183) should list what varies, one value per line with counts, and have no Entra ID device section.
      2. A cloud machine's Processor and Memory come from its size, once production's discovery roles can read sizes:
         - AWS `ec2:DescribeInstanceTypes`
         - Azure `Microsoft.Compute/locations/vmSizes/read`
         - GCP `compute.machineTypes.get`
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
![CleanShot 2026-12-16 at 17.22.56.png](attachments/2026/12/01M9ZY2PVAN4AYKYC9YPPFA9AW/CleanShot-2026-12-16-at-17.22.56.png)

Raised by Steve testing v0.50.0 on production, 16 Dec 2026. Follows COM-2574 (one panel per live instance).

## What's wrong
On **AST-183 Twingate Connectors** (9 live machines: 7 AWS, 2 Azure) the Overview's **Specification** box holds almost nothing. It has the summary line, crammed onto one line, and Form: Virtual (entered). Then comes an **Entra ID device · Link device** section that makes no sense for nine Linux connectors. In every instance panel below, **Processor** and **Memory** read **Not known**, although each machine's size (Standard_B2s, t3.micro, m7g.large) defines both.

## What people see after the fix

### 1. Specification sums up the machines, as lists
On an asset with more than one live machine, Specification shows what's true of the asset as a whole and what **varies** across its machines. Anything with more than one value is a **list, one item per line**, never run together on one line:

```
9 instances:
  7 AWS (eu-west-2 · Production, us-east-1 · Production)
  2 Azure (uksouth · CSP SoftCat)
Operating system:
  Ubuntu 26.04 on 4
  Ubuntu 24.04 on 3
  Ubuntu 22.04 on 2
Size:
  m7g.large ×6
  t3.micro ×1
  Standard_B2s ×2
Processor / memory (from the sizes):
  2 vCPU · 8 GB ×6
  2 vCPU · 1 GB ×1
  2 vCPU · 4 GB ×2
Public address: None
Last seen: 16 Dec 2026 (all 9)
Form: Virtual (entered)
```

- The figures above are illustrative. They come from the live machines at the time.
- **One value shared by all** reads on one line ("Public address: None", "Operating system: Ubuntu 24.04 (all 9)").
- **Several values** read as a list, the most common first, each with its count.
- Values a person entered for the asset (Form, make, model, serial, What it runs) stay as now, with "entered" beside them.
- Gone machines don't count.
- An asset with **one** machine keeps today's Specification exactly.

The same list rule applies wherever this box gathers several values, for example a row with "other sources say" values. Several values are listed, never comma-joined.

### 2. No Entra ID device section on a several-machine asset
- The **Entra ID device / Link device** section is hidden when the asset has more than one live machine. Linking a device belongs to a single machine, and with nine it isn't clear which one it would mean.
- If one is already linked, it still shows read-only with **Unlink**, so nothing is lost.
- Single-machine assets are unchanged.

### 3. Processor and Memory from the machine's size
- For a cloud machine, Compass looks up its size's specification when it discovers the machine: the number of processors (vCPUs) and memory, and the processor architecture where given (Graviton / arm64, x86_64).
  - AWS: the instance type's details.
  - Azure: the VM size's details in that region.
  - GCP: the machine type, where GCP discovery is on.
- The instance panels' **Processor** and **Memory** tiles then read, for example, "2 vCPU (arm64)" and "8 GB", marked "from AWS (size m7g.large)", instead of Not known.
- A machine's own server agent reading, where there is one, still comes first, as Specification's order of sources already says.
- Single-machine assets get the same tiles filled in.
- If the size can't be looked up (permission missing, unknown size), the tile stays Not known, and the discovery connection's last run says what's missing.

## Done when
- [ ] On production, AST-183's Specification shows the instance list (7 AWS / 2 Azure on separate lines) and the operating system, size and processor/memory summaries as lists with counts. No list is run together on one line.
- [ ] AST-183 has no Entra ID device section. A single Windows server still has it.
- [ ] Every AST-183 instance panel shows Processor and Memory from its size: m7g.large 2 vCPU / 8 GB, t3.micro 2 vCPU / 1 GB, Standard_B2s 2 vCPU / 4 GB.
- [ ] A single-machine cloud server (e.g. an EC2 or Azure VM asset) also shows Processor and Memory from its size.
- [ ] A server-agent machine keeps the agent's processor and memory.
- [ ] Polaris's technology asset tool returns the summary and the size-based processor and memory.
- [ ] Tests: summary with one shared value; with several values; with gone machines left out; single machine unchanged; size lookup for each cloud; missing permission leaves Not known and says so.

## Notes
- **Permissions on production** (Steve to grant, read-only):
  - AWS discovery role: `ec2:DescribeInstanceTypes`.
  - Azure: reading VM sizes / resource SKUs (`Microsoft.Compute/skus/read` or `Microsoft.Compute/locations/vmSizes/read`); the Reader role usually covers it.
  - Cache sizes per region; they rarely change.
- This is **native cloud discovery** (`core/discovery/aws/ec2.py`, `azure/compute.py`, `gcp/compute.py`), not Collection, so it knowing the clouds is fine. The Collection rule (ADR 0147 §9) doesn't apply.
- Likely **independent** if processor and memory are stored in the discovered resource's facts and the Specification tiles already read them. It joins the chain if the API shape changes for the summary rows.
- Code: `inventory/Specification.tsx` (summary rows, list rendering, Entra ID section), the instance panels from COM-2574, the specification builder in the backend (`tiles_per_server` / identity rows), the discovery readers above.
