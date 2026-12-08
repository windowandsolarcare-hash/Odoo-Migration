---
name: project_scheduling_proximity_morningfirst
description: "Scheduling offer-day policy rewrite — proximity + morning-first/no-gap, with REAL drive time. LIVE IN SHADOW 2026-12-07 (drive_time.py blob c19c5296 + scheduler.py blob f786b3ff). Replaces the old city->fixed-weekday map: any city offerable any open day (empty, or within ~20 min REAL drive of a job already on it), Hemet-run cities two-way-locked to Tuesday, within-day start = earliest reachable slot (morning-first/no-gap, fixes the afternoon-on-empty-day bug). Gated by SCHED_UNIFIED (off|shadow[default]|on); shadow logs new-vs-old to logger 'wsc.sched.proximity' and returns legacy. On-flip pending Lead's shadow-day review + 3 flip-gates."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-08T05:00:54.455Z
---

**What shipped (DJ-approved SCHEDULING_PROXIMITY_PLAN.md; LIVE IN SHADOW 2026-12-07).** The booking offer-day logic moved from "each city is locked to fixed weekdays (`CITY_WEEKDAYS`)" to a proximity + morning-first policy living in the ONE canonical place (`routers/owner/scheduler.py`). Builder = Specialists; Lead byte-QC'd the whole chain firsthand + served-confirmed.

**The policy (`_rank_days_new` in scheduler.py):**
- **Hemet two-way lock (exempt from proximity):** the Hemet-run cities are offered ONLY the Hemet weekday, and that weekday is offered ONLY to them. The set is DERIVED from `CITY_WEEKDAYS` = every city mapped to Hemet's weekday = **{hemet, menifee, banning, beaumont}** (Tuesday=weekday 1; Menifee/Banning/Beaumont already "ride the Hemet Tuesday run" per the CITY_WEEKDAYS inline comments). `_hemet_lock()` is the single source of truth. (DJ CONFIRMED 2026-12-07: "Tuesday = all four towns, as built" — NOT narrowed to literal-hemet-only.)
- **Every other city:** any open day is a candidate if it is EMPTY, or it already has a job within **~20 min REAL drive** of this customer.
- **★ Within-day START = `build_day_plan` `slots[0]` (earliest reachable slot)** = morning-first on an empty day, first-fit back-to-back after the last job on a busy day. This REPLACES the old geo-nearest-by-time `suggested_minute`, which produced the afternoon-on-an-empty-day bug (Linda offered Wed 2 PM). `slots` is built from `free = [s for s in _all_slots() if _reachable(s)]` (ascending, reachability already respects reserves + the fixed drive pad `DESERT_DRIVE_MIN=20 + SLOT_BUFFER_MIN=15` + the grid), so slots[0] is genuinely morning-first/no-gap WITHOUT touching `build_day_plan` (Rule 10/11). NOTE: the back-to-back start uses that FIXED pad, NOT per-customer real drive; real drive time governs eligibility + ordering only.
- **Order of offered days:** nearby-busy (tightest real drive) -> the city's usual weekday (empty) -> other empty days; capped at 4.

**Real drive time (`routers/owner/drive_time.py`, new):** `drive_minutes` / `drive_minutes_to_many(o_lat,o_lon,dests) -> [(minutes, source)]`. Source = **Google Distance Matrix API reusing the existing `GOOGLE_API_KEY`** (shared.py:87 — same key as property geocoding; NO new key). Cache = **Render Postgres `MEMORY_DB_URL`, table `wsc_drive_cache`** keyed by the rounded (5dp) origin+dest coord-pair; ONLY real Google results are cached (estimates never written). `_haversine` stays as a cheap pre-filter AND as the fail-open fallback. **FAILS OPEN on every path** (no key / API off / timeout / PG down -> haversine estimate tagged source='haversine', never raises). ★ DJ item: the "**Distance Matrix API**" must be ENABLED on that key's Google Cloud project (a console toggle, NOT a secret); until then calls return REQUEST_DENIED and it transparently falls back to the estimate.

**The switch — `SCHED_UNIFIED` via `sched_shadow.mode()` (sched_shadow.py:35, default 'shadow'):** `_rank_days_at`'s return is captured as `_legacy`; then: **off** = return legacy (no-op); **shadow** = compute the new set in a DAEMON BACKGROUND THREAD (`_day_cache=None`, zero added latency), log new-vs-old + the skip/shift reasons to logger **`wsc.sched.proximity`** (`ev:prox_shadow`), and RETURN legacy (zero customer change); **on** = return the new set (synchronous; falls through to legacy if the new policy errors/has no day). ★ `SCHED_UNIFIED` is a SHARED flag — it ALSO governs the pre-existing engine-A/B unification shadow, so flipping it to `on` flips BOTH at once.

**★ FLIP-GATE — clear ALL before flipping `SCHED_UNIFIED=on` (none block shadow):**
1. New options expose `near_drive_min`; legacy options expose `near_mi`. Alias `near_mi` into the new options (safest) OR confirm no surface renders `near_mi`, before the flip.
2. COMBINED FLIP (shared flag): the pre-flip review must cover BOTH the existing landing stats AND the new `wsc.sched.proximity` logs.
3. Live-shadow spawns a background thread doing ~window_days `build_day_plan` Odoo reads per ranking call — WATCH Odoo 429s during the soak; add sampling/throttle if noisy.

**Soak + next steps:** Lead's gate is "eyeball a few live-shadow days of `wsc.sched.proximity` before advising DJ's on-flip" — earliest review ~2026-12-10 (needs real traffic). **Slice 3** (collapse the `booking.py`/`dashboard.py` near-copies onto the one policy — the unification finish) is HELD; trigger = after the shadow-day review. The on-flip is DJ's call.

**How to apply:** to measure drive distance between two W&SC properties use `drive_time.drive_minutes*` (cache-first, fail-open) — don't re-call Google ad hoc. To change which cities lock to a service day, edit `CITY_WEEKDAYS` (still the single source; `_hemet_lock` derives the lock set from it). The offer-day brain is `_rank_days_new`; `SCHED_UNIFIED` governs whether it's live. Related: [[project_customer_cadences]], [[feedback_no_ai_offered_dates_use_link]], [[feedback_data_location_odoo_vs_postgres]], [[project_nextvisit_type_by_line_content_not_label]].
