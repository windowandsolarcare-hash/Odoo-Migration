---
name: project_scheduler_drive_time_cache
description: "Scheduler real drive-time = Google Distance Matrix reusing GOOGLE_API_KEY (needs Distance Matrix API enabled on the Cloud project), cached per coord-pair in Render PG wsc_drive_cache (MEMORY_DB_URL); haversine = pre-filter + fallback"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-08T04:31:58.236Z
---

Real drive time for the scheduler's ~20-min proximity gate (SCHEDULING_PROXIMITY, shipped 2026-12-07) lives in **`routers/owner/drive_time.py`**.

- **Source** = Google **Distance Matrix API** (`maps.googleapis.com/maps/api/distancematrix/json`), reusing the app's EXISTING `GOOGLE_API_KEY` (shared.py:87 — the same key already used for property geocoding, dashboard.py ~14601). NO separate key. ⚠ The **"Distance Matrix API" must be ENABLED on that key's Google Cloud project** (geocoding is a different API that's already on). Until it is, Google returns `REQUEST_DENIED` and the module transparently falls back to a haversine estimate (surfaced to DJ via Dispatcher 2026-12-07 as a console toggle, not a secret). Lead's note: if Google ever 403s "legacy", `Routes computeRouteMatrix` is the drop-in replacement.
- **Cache store** = **Render Postgres `MEMORY_DB_URL`** (same instance `sched_shadow` counters use — see [[feedback_data_location_odoo_vs_postgres]]), table **`wsc_drive_cache`** keyed by rounded origin+dest coord-pair (5 dp), cols minutes/source/updated. Warm-once (properties don't move) → pennies/month. **Only real Google results are cached**; haversine estimates are never written, so the moment the API is enabled the cache fills with real numbers (no stale fallback rows).
- **Contract**: `drive_minutes_to_many(o_lat,o_lon,dests)` → `[(minutes, source), ...]` (one batched DM call for cache misses); `drive_minutes(...)` single wrapper. `source` ∈ {'google','haversine'}. **FAILS OPEN** everywhere (no key / API off / timeout / PG down → haversine estimate, never raises). `scheduler._haversine` (miles) stays the cheap UPSTREAM pre-filter before any real lookup.
- **Where used**: `scheduler._rank_days_new` (the new proximity + morning-first/no-gap day-policy) gates a busy day's eligibility on `drive_minutes ≤ PROX_DRIVE_MAX_MIN (20)` and orders nearby-first. Wired into `_rank_days_at` behind `sched_shadow.mode()` (SCHED_UNIFIED: off|shadow|on, default **shadow** → logs new-vs-old on logger `wsc.sched.proximity`, returns legacy). The live ON-flip is gated on Lead's shadow-day review. Visit-type/pricing detection unrelated — see [[project_wsc_visit_type_by_line_content]].
