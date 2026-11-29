---
id: 01M8K997T8GRR4WMCRKECECNS0
created: 2026-11-29T09:13:24.040135Z
updated: 2026-11-29T09:13:43.51389Z
type: task
title: Server integrations reach Windows servers (PowerShell remoting) and Linux servers (SSH), for scripts and evidence
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2262
sprint: stm49ky
assignee: steve
label:
- feature
priority: low
task_status: todo
---
**On the chain** (new kinds of integration; likely a migration and API changes). Needs an ADR first: ADR 0189 left Windows server and SSH to be added when built.

## The idea (Steve, 28 Nov: Server stays generic, grouped by how Compass reaches it)
- **Server ▸ Windows server**: Compass connects by PowerShell remoting (WinRM over HTTPS) with a credential held like any other. Examples: IIS on a web server, a service on an app server.
- **Server ▸ Linux server (SSH)**: Compass connects by SSH with a key.
- Each kind can be an **action** integration (scripts change things) and a **Collection** integration (evidence reads that can only read, proved as SQL Server's are).

## To decide in the ADR
- What a script sends to such a server: a command Compass runs remotely, built and checked like a generated SQL command (only the script's own words, values as parameters), or something narrower.
- How a Collection login is proved read-only on Windows and on Linux.
- How it relates to the Server Agent (ADR 0187), which already reads servers from the inside.

**Done when:** the ADR is accepted and the kinds are built to it. The build is separate tasks.