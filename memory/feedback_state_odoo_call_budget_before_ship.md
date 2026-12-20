---
name: feedback_state_odoo_call_budget_before_ship
description: "Before shipping any screen/endpoint, state its Odoo call count per open + its idle/background Odoo load, and meet the per-screen call budget. Count TOTAL fleet load (× instances × cadence), never one request in isolation."
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-20T20:40:24.881Z
---

**DJ, 2026-12-20 (architecture correction, after the app was found making ~2,150 Odoo calls/HOUR while idle — ~97% from the prewarm loop):** the fleet optimizes each request in isolation ("20 Odoo calls is fine for this one screen") and never counts the TOTAL load across all screens + background jobs + instances, so it compounds and saturates Odoo.

**Standing rule — every builder, before shipping any screen/endpoint/background job:**
- State its **Odoo call count per open** (or per run) and its **idle/background Odoo load**.
- Meet the per-screen **call budget: ≤3 Odoo calls per open; 0 if served from a synced local copy.**
- Count the **TOTAL fleet load** = calls × web instances × cadence, NOT one request in isolation. A background poll that looks cheap per-run (e.g. a prewarm every 5 min) is huge at ×2 instances × 12/hr.
- Any new screen or change that ADDS background Odoo polling must justify it against the budget.

**Why:** Odoo answers ~2.6s/call when loaded (~10× normal), so N sequential calls = N×2.6s; and idle background loops (prewarm: 2 full feed builds + dashboard every 300s × 2 instances ≈ ~2,090 calls/hr) keep Odoo's workers busy continuously, degrading latency for everyone — the app was Odoo-load-bound by a warm loop, not by user traffic.

**How to apply:** the durable cure is a Render-Postgres read copy for daily-speed screens (HUD/texts/schedule/confirmations) with background incremental sync; money/record-of-truth + all writes stay in Odoo. Batch every N+1 into one query. Full plan: `ODOO_CALL_BUDGET_AND_ARCHITECTURE.md` (mirrored to Odoo-Migration/3_Documentation/). Related: [[feedback_data_location_odoo_vs_postgres]] [[feedback_lazy_on_demand_not_prefetch]] [[project_odoo_rate_config_param_tax_throttles_dj]] [[project_render_multiinstance_per_instance_cache]] [[feedback_root_cause_not_just_instance]]
