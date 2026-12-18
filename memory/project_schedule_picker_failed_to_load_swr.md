---
name: project_schedule_picker_failed_to_load_swr
description: "'Failed to load schedule' on v2_quote.html = 12s client abort of /api/upcoming's ~6.8s per-instance cold build; fixed 2026-12-17 (client 28s+retry + api_upcoming→_swr)."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-18T02:12:21.304Z
---

**Symptom:** DJ taps "Pick from scheduled jobs" on v2_quote.html and sees "Failed to load schedule — close and retry." Intermittent; server healthy; DJ fully authed.

**Root cause (took three wrong theories to land — don't repeat them):** NOT a 502, NOT auth, NOT a service-worker/client failure. `sw.js` passes `/owner/api/*` straight to network (only intercepts navigate + `/static/`), so sibling calls succeed. The real chain: `jfetch` (v2_quote.html) had a 12s `AbortController`; `/owner/api/upcoming` (`api_upcoming`, dashboard.py) did a synchronous ~6.8s Odoo rebuild on a cold cache; `_SCHED_CACHE` was a module-level in-memory dict and numInstances=2, so Render round-robin sent consecutive calls to cold instances → ~6.8s nearly every call → crossed the 12s cutoff (or dropped on field cellular) → `jfetch` returns null → "Failed." A client-aborted request leaves NO completed access-log line, which is why the endpoint looked like it "never hit the server" (it did; the handler was cancelled).

**Why it looked like a server timeout then not:** a 12s client abort cancels the handler mid-build → no 200/log line. Measure the REAL time with an authed call (Operator baseline = 6.83s, 200, days[] len 13).

**Fix shipped 2026-12-17 (two parts, both live + served-confirmed):**
1. CLIENT (v2_quote.html `loadPick`, commit 9f5cd784): raise the picker fetch to 28s + one auto-retry showing "Still loading the schedule…"; the retry warms the cache so it's usually fast.
2. DURABLE (dashboard.py `api_upcoming`, commit 4f9d4620): migrate onto the shared `_swr` serve-stale+single-flight helper (same pattern `/api/dashboard` already used — `_swr.swr('upcoming', _build_upcoming, ttl=8, cap=8, empty={})`), extracting the build into `_build_upcoming` and adding `_swr.bust('upcoming')` to `_sched_cache_bust`. Measured after: warm hit 0.17s vs cold 6.83s.

**Still open (parked with L3/L4):** `_swr` cache is PER-INSTANCE, so each of the 2 instances still eats ONE ~6.8s cold build (first hit after deploy/idle) before serving instant — round-robin can hit a cold one. The real cross-instance cure is a SHARED cache (Postgres) — config_parameter→Postgres theme. Until then the client 28s+retry is what covers a cold-instance hit. Ties [[project_render_multiinstance_per_instance_cache]], [[project_odoo_rate_config_param_tax_throttles_dj]], [[feedback_data_location_odoo_vs_postgres]].
