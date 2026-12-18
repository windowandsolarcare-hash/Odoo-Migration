---
name: project_swr_cache_per_instance_roundrobin
description: "In-process caches (_SCHED_CACHE, _swr) are PER-INSTANCE; numInstances=2 round-robin defeats single-user cache reuse → each instance pays one cold build. Serve-stale mitigates; shared cache (Postgres) is the true cross-instance cure."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-18T02:13:28.913Z
---

The Render app runs **numInstances=2** and every in-process cache is **per-instance** (a module-level dict in the running process). Render load-balances requests round-robin, so a single user's consecutive calls land on DIFFERENT instances — each with its own independent cache. **A per-instance cache therefore does NOT reliably speed up repeat calls for one user**: roughly half the hits land on a cold/other instance and pay the full build.

**Confirmed incident (2026-12-17):** DJ's "Pick from scheduled jobs" on `v2_quote.html` failed with "Failed to load schedule." Root cause chain (all verified firsthand — logs + Operator authed timing + code):
- `loadPick()` → `jfetch('/owner/api/upcoming')`; `jfetch` (v2_quote.html) aborts at a client timeout and returns null on any error → the "Failed to load schedule" branch.
- `/owner/api/upcoming` (`api_upcoming`, dashboard.py:7145) chains many ~2.5s Odoo reads → **~6.8s synchronous build**. Its cache was the plain 45s `_SCHED_CACHE` (dashboard.py:85) — a per-instance in-memory dict, fully cleared on every schedule mutation.
- Operator measured authed: cold build **6.8s**, and back-to-back calls showed **NO speedup** (6.85s then 6.76s) — because round-robin hit different cold instances. That ~7s request is fragile on DJ's field cellular (crosses the 12s client cutoff OR drops mid-flight → never completes a server access-log line, which is why the failing taps were ABSENT from Render logs while a stable-network call logged a clean 200).

**Why it was NOT: a 502/recycle (server healthy throughout), an auth/401 (DJ fully authed; a lone 401 in logs was a cookieless test curl — red herring), or the concurrent deploy (the first failure predated it).** A 401 on an owner endpoint IS logged; owner endpoints are owner-cookie-gated so a cookieless probe returns a fast `{"ok":false,"error":"auth required"}` 401 — do not mistake that for the user's experience.

**Fixes shipped 2026-12-17:**
1. Client resilience (commit 9f5cd784, v2_quote.html): schedule picker timeout 12s→28s + ONE auto-retry showing "Still loading the schedule…" (the retry rides the now-warm instance).
2. Durable (commit 4f9d4620, dashboard.py): migrated `api_upcoming` onto the shared **`_swr` serve-stale + single-flight** helper (`routers/owner/swr.py`), same pattern `api_dashboard` already used (dashboard.py:5354). Pattern: extract the build body verbatim into `_build_upcoming()` (returns the dict or raises — DROP the local try/except, because `swr()` NEVER raises into the caller: the builder runs in a daemon thread wrapped in try/except→pass, and `_cold` waits ≤cap then returns last-good or `empty`), thin wrap `val,_ = _swr.swr('upcoming', _build_upcoming, ttl=8.0, cap=8.0, empty={})`, and add `_swr.bust('upcoming')` into `_sched_cache_bust()`. Confirmed live: warm instance **0.17s** vs cold **6.83s**.

**Why:** serve-stale makes each instance instant AFTER its one cold build, and last-good survives busts (unlike the old `_SCHED_CACHE.clear()`), so warm loads no longer pay the ~7s. **But SWR is still per-instance** — each of the 2 instances pays one ~6.8s cold build on first hit / post-deploy, so the client retry still earns its keep.

**How to apply:**
- Don't trust an in-process cache to fix a single-user repeat-call slowness while numInstances>1 — prove it with a back-to-back timing; "no speedup" = round-robin hitting cold instances.
- For a hot owner endpoint doing a heavy synchronous Odoo build, the proven in-codebase fix is the `_swr` serve-stale migration (reference `_build_dashboard`); don't hand-copy SWR blocks.
- The TRUE cross-instance cure (so both instances share ONE warm copy) is a **shared cache (Render Postgres / Redis)** — parked with the L3/L4 Odoo-cut levers. Ties to [[project_odoo_rate_config_param_tax_throttles_dj]] (every avoided rebuild also cuts Odoo RPC load). The STALENESS facet of the same per-instance reality (invalidate via a shared store, not an in-memory flag) is [[project_render_multiinstance_per_instance_cache]].
- Don't add such endpoints to the `main.py` prewarm cycle just to warm the first hit — it re-inflates idle Odoo load (prewarm cadence was deliberately halved for rate relief); serve-stale already makes the first-hit cost a one-time ~7s per instance.
