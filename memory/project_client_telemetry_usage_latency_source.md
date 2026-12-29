---
name: project_client_telemetry_usage_latency_source
description: Real DJ usage + field latency live in the wsc_client_telemetry PG table (memory-pillar); query it read-only instead of guessing hot screens
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-29T09:22:52.726Z
---

The app's client telemetry is a **data source for real usage and real field latency** — query it read-only via the Render MCP, no secret needed.

**Where:** table `wsc_client_telemetry` on the **memory-pillar Postgres** `dpg-danl5vqjnfac7390g8g0-a` (telemetry_store.py resolves MEMORY_DB_URL as its fallback DB). Written by `routers/owner/telemetry.py` (`POST /owner/api/telemetry/beacon`, zero-Odoo, fire-and-forget). Read endpoints `/owner/api/telemetry/rate` + `/nav_stats` need NOTIFY_SECRET, but **`mcp__render__query_render_postgres` reads the table directly** (read-only) — use that.

**Rows by `kind`:** `nav` (every screen navigation — prev_page/nav_type/page), `slow_api` (any client fetch that crossed ~3 s — `data->>'url'` + `elapsed_ms`), plus failures (`timeout`/`fetch_error`/`http_error`/`unhandled`/`sw_reload`). `page` is a short code or path; `client_id` is a stable per-device id (DJ's phone was the sole owner-API device in the 2026-12 pull).

**How to use:**
- Most-used screens → `SELECT page,count(*) FROM wsc_client_telemetry WHERE kind='nav' ... GROUP BY page`.
- Real latency offenders → group `kind='slow_api'` by `split_part(data->>'url','?',1)`; use **p50/p95** (`percentile_cont`), NOT avg — avg is inflated by phone-asleep/backgrounded-tab maxes (payroll "2 h", weather "3.8 h" are artifacts). `n` = how OFTEN it was slow (slow_api only logs the slow tail, not all calls).

**2026-12-29 finding:** DJ's top screens (Command 535 / Inbox 518 / v2_job 451 / Home 175 / HUD 172 navs/60d) are fed by chronically-slow endpoints — `dj_alerts` & `feed/live_list` crossed the slow line 2,300+ times (p50 ~3.9 s), `feed/badge` p50 8.2 s, `sched/states` p50 9.9 s, **`inbox/send` p50 10.7 s** (Bobbie's held-send tap = 11,297 ms, client-measured — so the send IS instrumented client-side). Same root cause as [[project_payment_closeout_429_durable_retry]]'s neighborhood: one screen action fans out into many Odoo round trips, and timer-driven pollers (dj_alerts/feed/*) both slow the screen and flood Odoo at tap time. Benchmarked 2026-12-29: one Odoo config-param op ~86–826 ms (avg ~300) vs a Postgres op ~0.016 ms DB-time (~1 ms with app network). Chatty-path static scanner: `scratchpad/odoo_chatter_scan.py` (ast per-function transitive Odoo-leaf count + loop N+1 flags). See [[feedback_data_location_odoo_vs_postgres]].
