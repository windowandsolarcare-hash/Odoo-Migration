---
name: project_booking_city_alias_map
description: "Booking page dead-ended for customers whose stored city is a community NICKNAME not in CITY_WEEKDAYS (e.g. 'Sun City'); fix = scheduler.CITY_ALIASES (data-derived) + service_city() applied in booking.api_me + a no-dead-end page fallback. Sun City = MENIFEE (ZIP 92585), NOT Palm Desert."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-09T00:48:27.886Z
---

**The bug (fixed + live 2026-12-08, commit 2e980b1b):** a returning customer's booking link (`/book`, `static/booking/index.html` `loadMe`) pre-selects their serviced city by an EXACT-string match of `me.property.city` against the `/book/api/cities` option list (= `CITY_WEEKDAYS` keys). A stored city that is a community/nickname name not in that list (e.g. "Sun City") never matched, and the `if(sel.value){…}` guard then SUPPRESSED `loadDates` → blank city AND no dates (dead end).

**The fix (3 additive changes, Lead byte-QC'd):**
1. `routers/owner/scheduler.py` at the `CITY_WEEKDAYS` seam (L~806): `CITY_ALIASES` dict + `service_city(city)` helper (exact whole-field case-insensitive alias → serviced city; any other value, incl. one already matching CITY_WEEKDAYS, returned UNCHANGED). This is the single canonical seam.
2. `routers/booking.py` `api_me` (after `prop = prop or {}`): lazy-import `service_city`, normalize `prop['city']` on a COPY (`dict(prop)`), try/except fail-open. So `me.property.city` arrives already = the serviced city → the page's exact-match pre-select succeeds server-side.
3. `static/booking/index.html` `loadMe`: one added `else { loadDates(S.city); }` — if the city still isn't an option, DON'T dead-end: `/book/api/availability` already returns "pick a day & we'll confirm" request days for an unmapped city (`_open_dates_for_city` `unmapped` path), and the picker stays visible.

**★ The alias TARGETS were DERIVED FROM REAL DATA, not guessed — and the data overturned DJ's premise.** DJ/Dispatcher said "Sun City = Palm Desert (Sun City Palm Desert)." FALSE for our customers: all our "Sun City" props (incl. Ellen Fix, 35940 Royal Vista Way) are ZIP **92585** = the RIVERSIDE Sun City / **Menifee** (Hemet Tuesday run); ZERO are in Palm Desert's 92211. A blind Sun City→Palm Desert alias would have mis-routed them ~45 mi to the wrong valley. **Derivation rule:** bucket all W&SC property records (`company_id in [1,False]`) by `city` vs `CITY_WEEKDAYS`; for each UNMATCHED city, find which serviced city shares its ZIP; alias ONLY where it shares a ZIP with EXACTLY ONE serviced city. Result: `sun city→Menifee` (92585), `bermuda dunes→Indio` (92203), `san jacinto→Hemet` (92582), `four seasons→Hemet` (92545 Del Webb), `cherry valley→Beaumont` (92223). Ambiguous (Thousand Palms, 92276 shared across 3) and true out-of-area (Winchester/Upland/etc.) are intentionally NOT aliased — they ride the no-dead-end request-day fallback.

**Why / how to apply:** adding a serviced-city nickname → add it to `scheduler.CITY_ALIASES` (the one seam), don't scatter it. Prove the target from the shared-ZIP rule, never a name hunch — this is the "verify, don't trust" case ([[feedback_odoo_verify_content_not_status]], [[feedback_no_guessing_on_fields]]). `service_city` is also available to owner-side scheduling if ever needed, but as of 2026-12-08 it is wired ONLY into `api_me` (booking scope); don't assume `_rank_days_at`/`_open_dates_for_city` alias on their own. Related: [[project_scheduler_drive_time_cache]].
