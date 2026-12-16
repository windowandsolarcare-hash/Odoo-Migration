---
name: project_odoo_rate_config_param_tax_throttles_dj
description: "Our app's ir.config_parameter RPC volume shares DJ's Odoo account rate budget and throttles his OWN interactive Odoo (e.g. the subscription/billing page); the feed-build cadence was the driver. Bundle A (2026-12-16, commit 5aaa908c) cut it."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-16T21:53:33.785Z
---

**2026-12-16 live-ops:** DJ's Odoo subscription-payment page showed "browse slowly, too many requests" and a customer payment stalled. Root insight (firsthand, Render logs): the app's Odoo RPC volume and DJ's human Odoo browsing share the SAME Odoo account rate budget (both auth as uid=2), so a high app call rate directly throttles DJ's own interactive Odoo. Cutting the app's steady rate is the lever.

**What dominates the rate:** the 429 lines are almost entirely `ir.config_parameter.get_param` / `search_read` — the "config_parameter blob app-data tax" (feed pins, slot_offers, inbox labels, ideas, caches, daily_status, spam lists, quote overrides all live as Odoo config_parameter blobs; every read/write = an RPC). See [[feedback_data_location_odoo_vs_postgres]] (operational/high-write data belongs in Render Postgres — the real cure, a later migration).

**Two drivers (Specialists' inventory, Lead-verified):**
- IDLE: the prewarm loop (`main.py` `_prewarm_loop`, was `_asyncio.sleep(150)`) rebuilt feed(False,True)+feed(False,False)+dashboard ≈53 RPC/cycle × 2 web instances /150s ≈ **42 RPC/min** at idle, ~all config_parameter.
- DJ-ACTIVE (the real throttle on him): the needsyou banner (`v2_needsyou_banner.js`) polls `/feed/live_list` every 30s on EVERY visible owner surface, but `feed.py` `_LIVE_TTL` was 8.0s — so the 30s poll ALWAYS missed cache and kicked a fresh ~17-RPC feed build every tick, per surface. 2-3 surfaces → DJ-active 120-150 RPC/min.

**Bundle A fix (shipped 2026-12-16, commit 5aaa908c, Lead byte-QC'd):** two constants, reversible —
- `main.py` prewarm `sleep(150)→(300)` — halves idle baseline (~42→~21 RPC/min).
- `feed.py` `_LIVE_TTL = 8.0→45.0` — the 30s banner poll now HITS cache (surfaces share the (False,False) key) instead of rebuilding; removes the DJ-active build storm. `_bust_live_cache` on any ack/action still clears instantly, so actioned cards stay instant; only PASSIVE freshness lags ≤45s.
Post-deploy (live 21:48 UTC): zero 429s. NOT a conclusive before/after (short window + acute throttle had eased when DJ stopped fleet churn) — called fixed on symptom-gone + structural arithmetic, monitoring.

**Parked levers (not yet shipped, need a calm window):** SK = drop the redundant `_assemble_live_build(False,False)` prewarm warm to single-key — QC-clean but HELD (code deletion → CLAUDE.md rule 10 needs DJ's explicit OK; DJ hadn't answered). L3 = in-process TTL cache for `get_param` in the shared Odoo layer (biggest absolute cut, touches shared.py → careful isolated pass). L4 = bulk-read remaining per-item get_param (the `_bulk_convs` pattern).

**Operational lesson:** pace fleet deploy/read churn against Odoo's rate limit — intensive churn self-induces the 429s that then blank the HUD and throttle DJ. Related: [[project_hud_live_list_blank_malformed_card]], [[project_payment_path_no_timeout_502_donna]].
