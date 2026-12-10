---
name: project_service_city_zip_ambiguous
description: "City-name aliases that span >1 service area (e.g. 'Sun City' = Riverside/Menifee 92585 OR Palm Desert 92211) MUST resolve by ZIP, never name alone — name-only aliasing misrouted a Sun City Palm Desert customer ~90mi to Menifee; service_city() is now zip-aware"
metadata:
  node_type: memory
  type: project
  originSessionId: 0c13ca66-cba4-46fa-a848-bc5d46668894
  modified: 2026-12-10T15:19:00.643Z
---

**2026-12-10 — "Sun City always maps to Menifee" misroute root cause + zip-aware fix (routers/owner/scheduler.py `service_city` + its one caller routers/booking.py).**

**Bug:** `service_city(city)` in scheduler.py canonicalized a nicknamed city to its serviced city by an exact **name-only** dict lookup (`CITY_ALIASES`). It had `'sun city': 'Menifee'` (derived 2026-12-08, assuming Riverside Sun City / ZIP 92585 / Hemet-Tuesday run). But "Sun City" is **ambiguous** — it is ALSO **Sun City Palm Desert** (ZIP 92211 → Palm Desert, Wednesday run), ~90 mi away. So every Sun City Palm Desert customer got routed to Menifee's Tuesday Hemet run (wrong area + wrong day). Trigger: Ellen Fix (partner 27352). The ONLY caller is booking.py:770 (`/api/me` customer-lookup prefill), which **already had `prop['zip']`** (both prop-seed queries fetch it) but wasn't passing it.

**Fix shipped (2026-12-10, scheduler commit 1c502d31 + booking commit b29775a6, Lead byte-QC GREEN, deployed==staged byte-identical):**
- Pulled the ambiguous `'sun city'` OUT of the name-only `CITY_ALIASES` into a new `AMBIGUOUS_CITY_ZIP = {'sun city': {'92585'/'92586'/'92587': 'Menifee', '92211': 'Palm Desert'}}`.
- `service_city(city, zip_code=None)`: ambiguous name → resolve by ZIP (`z = str(zip or '').strip()[:5]` — handles `'NNNNN-NNNN'` and int); **no/unknown ZIP → return the city UNCHANGED** (flagged / falls to the page's request-day fallback, never silently guessed/misrouted). Non-ambiguous → unchanged `CITY_ALIASES.get(key, city)` (the 4 clean aliases bermuda dunes/san jacinto/four seasons/cherry valley untouched). `zip_code=None` default = backward-compatible (deploy-order safe: a 2-arg call hitting the old 1-arg sig → TypeError → booking's try/except → city unchanged, fail-open).
- booking.py:770 now passes `_service_city(prop.get('city'), prop.get('zip'))`.
- 18/18 behavioral unit cases pass (incl. 92211→Palm Desert, no-zip→unchanged, all 4 aliases w/o zip, single-arg back-compat).

**Why this is the governing principle:** a city NAME alone is not a routing key when the name exists in more than one service area. Such names belong in `AMBIGUOUS_CITY_ZIP` (resolve by zip), NOT `CITY_ALIASES`. Routing is city/zip-based; **nothing in scheduler.py or booking.py reads `x_studio_service_area`** (confirmed 2026-12-10), so a blank service_area is moot for the schedule.

**Data lesson (the circular-derivation trap):** the 2026-12-08 sweep found "all 4 Sun City props = 92585" — but one of those 4 was Ellen's PROPERTY 27353 (`35940 Royal Vista Way`), itself **mis-zipped 92585** for what her CONTACT record called Palm Desert/92211. So the bad record **reinforced the wrong default**. A data-derived alias is only as good as the records; an ambiguous name needs zip-gating regardless of what the current sample shows. The booking path seeds from the **property**, so the code fix alone can't re-route a customer whose property zip is itself wrong — the property zip must be corrected too. **Ellen's property-zip (27353 → 92211) is a BUSINESS FACT gated on DJ** (Lead, 2026-12-10): with zero job history to confirm Palm Desert vs Riverside and conflicting source data, DJ confirms which Sun City before the data stands; the CODE class-guard is correct either way. **Resolution:** Lead ran a factual address lookup — `35940 Royal Vista Way` = Palm Desert, CA **92211** (Redfin), matching her contact city; and DJ's original request (via Dispatcher) reportedly said "She means Sun City in Palm Desert… correct her address to Palm Desert." So 92211 is correct, 92585 was the mis-type; framed to DJ as a keep-as-is confirm (revert only if DJ says Riverside — unlikely). See [[feedback_root_cause_not_just_instance]], [[feedback_no_guessing_on_fields]], [[project_edit_lines_strand_draft]].
