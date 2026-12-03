---
id: 01M8Y063ENRPDANMWZ7XT5GCRZ
created: 2026-12-03T13:06:02.837565Z
updated: 2026-12-03T13:06:43.836368Z
type: task
title: A Version match vulnerability raised from a package that's no longer judged (a fallback or old kernel, a leftover or removed package) closes saying why, not "Fixed, confirmed by Version match"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2405
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Fix-forward for COM-2403** (merged, PR #2410). Independent. Found 3 Dec on production with datadogmonitor (AST-176).

## What happens now
- After the clean-up, Version match raised **14 vulnerabilities on datadogmonitor** (VUL-845 onwards, "The linux 6.8.0 package has a known flaw"). They're kernel 6.8.0-151's fixes judged against the **6.8.0-149 fallback** kernel, which the server isn't running.
- COM-2403 stops judging the fallback, old kernels, leftover packages from an earlier release and removed (`rc`) packages. Its builder notes that vulnerabilities raised from them **close at the server's next read**.
- They would close as **"Fixed, confirmed by Version match"**. That claims a fix was installed when nothing changed on the server; Compass simply stopped (wrongly) counting them.

## What Steve wants
- A Version match vulnerability whose package is **no longer judged** closes with the reason, as Compass's:
  - "Closed: kernel 6.8.0-149 is a fallback the server isn't running";
  - "Closed: an old kernel, no longer judged";
  - "Closed: left over from an earlier release";
  - "Closed: the package is no longer installed".
  - Not Fixed, and not counted in the Overview's fixed figures or average days to fix.
- **Fixed, confirmed by Version match** stays for the real case: a read shows the fixed version installed.
- A person's Accepted or False positive stands. Nothing new is raised for a package that isn't judged.
- If that package is judged again later (for example the fallback becomes the running kernel), it reopens as today.

## Done when
- On production after release, datadogmonitor's 14 close with "Closed: kernel 6.8.0-149 is a fallback the server isn't running", and the Overview's fixed count doesn't rise by 14.
- A test covers each reason, and a real fix still closing as Fixed.