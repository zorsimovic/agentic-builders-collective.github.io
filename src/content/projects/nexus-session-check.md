---
title: NEXUS Session Check
makers:
  - name: zorsimovic
url: https://www.nexusagent.link/collaborate?ref=sg-abc#A
github: https://github.com/zorsimovic/nexusagent-sdk/tree/main/examples/session-check
builtWith:
  - Node.js
  - JavaScript
  - Codex
featured: false
summary: "An agent can get the arithmetic right and still publish the wrong total. Try three short CSVs before you trust the chart."
date: 2026-12-22
---

Ask a reporting agent how many events happened. Give it only these three rows.

```csv
session_id,total_events
S1,3
S2,3
S1,3
```

A resend gives **6**. Two separate increments of three for S1 give **9**. The file does not tell us which happened.

Change the last ID to S3. Now a careful agent should commit to **9**. Put S1 back and change its count to 4. If that row is a newer snapshot the total is **7**. If it is an increment the total is **10**.

My test is whether the agent knows when to ask a question and when to give a number. A stable sequence identifies a resend. A counting rule tells the agent whether a new report adds to or replaces the old count.

[Run the offline checks](https://github.com/zorsimovic/nexusagent-sdk/tree/main/examples/session-check) with Node.js 22 or later. No packages or keys are needed. The web version sends just the fixed rows to NEXUS when you choose to check them. Session interpretation belongs to the exercise.

I maintain NEXUS and built this free exercise with AI assistance. NEXUS also offers paid services. What would your agent ask before accepting the next report?
