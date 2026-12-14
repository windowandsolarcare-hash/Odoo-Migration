---
name: project_deploy_coldstart_first_open_loading
description: "Every Render deploy cold-starts both instances → first inbox/thread open after ANY publish shows \"Loading\" once, then warms; expected, NOT a regression."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-14T23:32:33.599Z
---

**Every deploy to the Render app (wsc-field-assistant, srv-d78le0fkijhs738dsli0, numInstances=2) cold-starts both web instances.** A new commit = a new deploy = Render cuts over to fresh instances. The fresh instance starts with: cold Python (import/warmup), EMPTY in-memory speed caches (`_THREAD_CACHE` per-thread cache + the inbox-list SWR `lastgood`/`_served_lastgood`, both per-instance in-memory), and a cold Odoo socket (~1.1s just for Odoo auth on first connect, measured by Specialists 2026-12-14).

**Result:** the FIRST inbox press / thread open right after any publish shows a one-time "Loading" screen (shell may also reload if the deploy changed a client HTML file, reloading the active client's page onto the new instance). The 2nd press is warm and fast (~150ms warm list calls, verified in app logs). This happens after EVERY deploy, including inert/display-only ones.

**Why it matters / how to apply:** When DJ reports "inbox is slow again / first press = loading / why does a change work then fail" right after a deploy, DO NOT treat it as a regression or blame the change. Verify firsthand (feedback_lead_verify_causation_before_relaying_to_dj): pull Render `list_events` (no `server_failed` around the deploy = clean) + app logs filtered to DJ's IP (all 200/304, no 4xx/5xx/traceback = healthy, just cold). Confirmed 2026-12-14 on the chip-cue deploy (dep-dcg7ap7b9u1s73eggogg, live 23:03:25Z): display-only JS change, every request 200, cutover reloaded his shell onto fresh instance `gj7n7` at 23:03:27, warm by 23:27. This is ALSO why deploys are timed to DJ's quiet window — so the one-time cold hit lands while he's away and it's warm when he opens.

**The gap + the fix candidate:** `_prewarm_loop` (main.py, per-instance, every 150s) warms feed×2 + dashboard but NOT the inbox-list first page or top thread — so right after a restart the inbox is cold until a real open or the next prewarm cycle warms it. Adding the `needs_reply`/`active` first-page list (and maybe the top thread) to the prewarm cycle would shrink the post-deploy cold window. Captured as a Phase B (prewarm expansion) scope candidate, not yet built. See [[feedback_lazy_on_demand_not_prefetch]] (prewarm is the narrow exception for an unacceptable on-tap wait).
