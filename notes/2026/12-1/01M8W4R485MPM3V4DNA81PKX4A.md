---
id: 01M8W4R485MPM3V4DNA81PKX4A
created: 2026-12-02T19:47:18.917933Z
updated: 2026-12-02T19:47:18.917933Z
type: task
title: 'Investigate: the server agent finds runtimes and packages that never appear in Programs and Features (Node.js via NVM, per-user or unzipped Python, Java, …) so the Security Feed can watch them'
priority: medium
assignee: steve
task_status: backlog
label: improvement
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2368
---
**Investigation** (no build yet). The result is a short write-up with options, a recommendation, and an ADR if it changes what the agent reads (ADR 0187 / 0188). Raised by Steve, 2 Dec, while triaging production's discovered software.

## Why
On Windows the agent lists software from the same place as **Programs and Features**: per-machine installs, plus per-user installs only for profiles loaded at the moment it reads. That misses runtimes that get regular security fixes:
- **Node.js installed through NVM for Windows.** NVM downloads Node.js versions into a folder and switches between them, and none is ever registered. Production has "NVM for Windows" on one server, so Node.js is very likely there and invisible.
- **Python installed per-user** (the python.org installer's default). Only the launcher, installed for everyone, shows reliably. Production has "Python Launcher" on the same kind of server and no Python. Embedded or unzipped Python never shows.
- Likely others: Java (zip/portable JDKs), PHP, Ruby, Go, and runtimes bundled inside applications.

So an unpatched Node.js or Python can sit on a server with nothing in Compass to say so.

## Questions to answer
1. **Finding runtimes.** Which reliable ways show a runtime is present, and its version?
   - known install folders and executables (node.exe, python.exe, java.exe) and their file versions;
   - NVM's own folder of installed versions;
   - every user's profile, not just loaded ones;
   - PATH entries;
   - running processes as a hint.

   How costly is each per read, Windows and Linux?
2. **Packages.** The agent's osquery can already list **python_packages** and **npm_packages** (and chocolatey_packages on Windows). Is reading them worth it?
   - How many rows on a typical server?
   - Does the Security Feed or a vulnerability source know these as products?
   - Would they flood Discovered ▸ Software (compare the 31 hidden Linux distribution packages, COM-1084)?

   Options: runtimes only, or packages shown separately and hidden by default like OS packages.
3. **How it shows.** A runtime found this way appears on Discovered ▸ Software like any other software, saying where it was found (folder, NVM, per-user). Several versions side by side (NVM) appear as separate major versions.
4. **Cost and safety.** Read time and size on a busy server; nothing that runs the runtime itself; read-only, as the agent is today.

## Done when
- A note on this task answers the four questions with a recommendation (do nothing, runtimes only, or runtimes plus packages) and an estimate.
- If the recommendation is to build it: follow-on tasks are proposed and an ADR is drafted for Steve to accept.
- Checked against production's server with NVM and Python Launcher: what the recommended approach would have found there.