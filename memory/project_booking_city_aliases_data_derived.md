---
name: project_booking_city_aliases_data_derived
description: "Booking page & scheduling normalize nickname/community city strings to their real serviced city via CITY_ALIASES + service_city() in routers/owner/scheduler.py. Aliases DERIVED FROM REAL STORED ZIPs, never guessed from the name. ★ REFINED 2026-12-10: 'sun city' is AMBIGUOUS (both Riverside/Menifee 92585 AND Sun City Palm Desert 92211) — moved out of name-only CITY_ALIASES into zip-gated AMBIGUOUS_CITY_ZIP; service_city is now zip-aware. See project_service_city_zip_ambiguous."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-10T15:19:50.069Z
---

**★ REFINED 2026-12-10 — see [[project_service_city_zip_ambiguous]] (supersedes the 'sun city'→Menifee-always behavior below).** The name-only `'sun city': 'Menifee'` alias misrouted a real Sun City PALM DESERT customer (Ellen Fix, 92211) ~90mi to Menifee. "Sun City" is AMBIGUOUS (exists in two service areas), so it was pulled OUT of the name-only `CITY_ALIASES` into a zip-gated `AMBIGUOUS_CITY_ZIP`, and `service_city(city, zip_code=None)` is now ZIP-aware (known zip wins; no/unknown zip → unchanged/flagged). The 4 unambiguous aliases below stay name-only. The lesson "derive from ZIP, never the name" STANDS — strengthened: an ambiguous NAME must resolve by zip at call time, not by a single stored sample (the 12-08 "all 92585" sweep was polluted by Ellen's property, itself mis-zipped 92585). Original 2026-12-08 note follows (historical).

**Shipped 2026-12-08 (DJ approved). Fixes: booking page pre-filled a BLANK city + NO dates for customers whose stored city is a community/nickname that is not itself a serviced city (e.g. "Sun City").**

**The seam (routers/owner/scheduler.py, right after CITY_WEEKDAYS ~:810):**
- `CITY_ALIASES` dict (~:819) + `service_city(city)` (~:828). `service_city` returns the canonical CITY_WEEKDAYS city for a nicknamed string via **exact whole-field, case-insensitive** match (`CITY_ALIASES.get((city or '').strip().lower(), city)`); ANY other value — including one that already matches CITY_WEEKDAYS, and `''` — is returned UNCHANGED. Purely additive, fail-safe, no imports.
- `routers/booking.py` `api_me` (~:768): normalizes `prop['city']` through `service_city` so the booking PAGE receives a real serviced city and can pre-select it + show real days. The import is **LAZY (inside the function)** — `from routers.owner.scheduler import service_city` — because **scheduler.py imports routers.booking at module top (boot)**, so a module-top import here would be a circular-import crash. Wrapped in try/except (fail-open: a hiccup leaves the city untouched; the page's own fallback still shows request days). Same lazy-import-with-fallback shape already used by `_open_dates_for_city` in booking.py.
- `static/booking/index.html` (~:282): added an `else { loadDates(S.city); }` after the `if(sel.value)` branch — a city not in the serviced option list no longer dead-ends (blank card + no dates); it loads request days and keeps the picker visible so the customer can change it.

**The 5 aliases — DERIVED FROM REAL CUSTOMER DATA, not guessed (rule: shared-ZIP-with-exactly-ONE-serviced-city):**
- `sun city` -> **Menifee** (all 5 props ZIP 92585 = Riverside Sun City, Hemet Tue run)
- `bermuda dunes` -> Indio (5 props ZIP 92203)
- `san jacinto` -> Hemet (9 props ZIP 92582/92583)
- `four seasons` -> Hemet (ZIP 92545, Del Webb Four Seasons)
- `cherry valley` -> Beaumont (2 props ZIP 92223, Hemet Tue run)
- `thousand palms` left OUT (ambiguous ZIP) -> handled by the no-dead-end fallback.

**★ KEY GOTCHA / why data-derivation matters:** Lead's first example guess was "Sun City = Palm Desert" (Sun City Palm Desert is a real community). The REAL data contradicts it — 5/5 of our Sun City props are ZIP 92585 (Riverside Sun City / Menifee), ZERO in Palm Desert's 92211. A blind Palm-Desert alias would have mis-routed all of them ~45mi out of area. **Rule: derive city aliases from the actual stored ZIPs, never from the name.** Verified firsthand in Odoo (`res.partner` city ilike, company_id in [1,False]).

**Why: ** nicknamed-city customers hit a dead-end booking page. **How to apply:** to add a new community alias, confirm its stored props' ZIP maps to exactly one CITY_WEEKDAYS city, then add a lowercased key to `CITY_ALIASES`; never guess from the city name. CITY_WEEKDAYS stays the single canonical source. Related: [[project_scheduling_proximity_morningfirst]], [[feedback_reconcile_approval_scope_to_live_data]], [[feedback_no_guessing_on_fields]].
