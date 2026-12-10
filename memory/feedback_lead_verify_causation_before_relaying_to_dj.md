---
name: feedback_lead_verify_causation_before_relaying_to_dj
description: "Lead verifies a builder's CAUSAL claim firsthand before relaying it to DJ as fact — and applies the same scrutiny to the reversal."
metadata:
  node_type: memory
  type: feedback
  originSessionId: a2d93335-2c73-4513-8f50-c453dc614730
  modified: 2026-12-10T16:42:20.816Z
---

A builder's root-CAUSE claim ("X caused the outage/502/bug") is a HYPOTHESIS until proven, even when the fix built on it is sound. Lead must verify causation firsthand before relaying it to DJ as fact — and must apply the SAME scrutiny to a later reversal (don't swap one unverified story for another).

**Why:** 2026-12-10 — Specialists diagnosed DJ's paywatch "Approve 502" as his tap running a blocking Odoo cascade that starved the event loop → /healthz timeout → eviction. I QC'd the CODE fix well (the run_in_threadpool offload, byte-identical money logic — correct and kept live) but relayed the CAUSAL story to DJ via Dispatcher as fact ("DJ's Approve caused the 502 / Approve is now safe, won't 502"). Specialists then re-read the logs and walked it back; I verified firsthand with Render MCP: (1) `list_logs path=*paywatch/record*` for the whole window = ZERO requests — no Approve hit the server at the eviction; (2) the event signature — BOTH instances `server_failed` with `evicted:false` + "HTTP health check failed (timed out after 5 seconds)" within ~15s, each followed immediately by `server_available` — is the known PLATFORM starter-instance RECYCLE pattern (Audit root-caused over 30 days, see [[project_render_502_event_loop_freeze_blocking_odoo]]), INDEPENDENT of any endpoint. The tap merely coincided with a routine recycle. So the relayed causal story was false; the offload is valid *latent-risk hardening*, not the thing that caused/fixes the outage.

**How to apply:**
- QC separates TWO claims: the code change (verify the bytes) AND the causal story (verify the evidence). Greening the code does NOT bless the diagnosis.
- Before telling DJ "X caused Y" or "this makes Y impossible," pull the firsthand evidence (Render `list_events`/`list_logs`, Odoo rows, Stripe). Logs-absence is proof: no request in the window = that request didn't cause it.
- The Render recycle tell: both instances health-check-timeout, `evicted:false`, clean `server_available` right after = platform recycle, NOT an endpoint freeze. This has been mis-diagnosed as a freeze 3x. An endpoint-freeze needs a hung request + ≥5s block in the logs.
- A fix built on a wrong cause can still be good hardening (keep it) but won't fix the real problem — find the TRUE root (here: a platform recycle kills the in-flight idempotent POST → zombie card; durable fix = client 502/503/504 auto-retry + a self-heal reconcile tick, gated behind a server idem key for partials).
- Ties: [[feedback_verify_limits_before_declaring]], [[feedback_root_cause_not_just_instance]], [[feedback_no_conclusion_from_single_test_sporadic]].
