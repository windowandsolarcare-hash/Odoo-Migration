---
name: project_hemet_wed_swap_and_lock_trap
description: Booking days swapped Hemet-run↔Coachella (Tue↔Wed) 2026-12-27; the _hemet_lock weekday-derived swallow trap; dateless/postponed SO must route to the day-picker.
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-27T09:07:41.954Z
---

**LIVE 2026-12-27** (dual-green Lead byte + Audit; booking.py `375e58e7` + scheduler.py `02c14edb` @ `fa863444`). Clean Tuesday↔Wednesday booking-day SWAP + a postponed self-schedule fix. Trigger: Roberta "Bobbie" Davis (SO 17412/004810, Hemet, Postponed) — her self-schedule link showed a dead Dec 30 and offered only Tuesdays.

**CURRENT booking days (Mon=0) after the swap** — `scheduler.CITY_WEEKDAYS` (source of truth) + `booking.CITY_SCHEDULE` (fallback), kept byte-in-sync:
- **Wednesday [2]:** hemet, menifee, banning, beaumont (the Hemet "Pass-area" run — moved FROM Tuesday).
- **Tuesday [1]:** indio, la quinta, + indian wells/cathedral city (these two also keep Thursday → `[1,3]`). Moved FROM Wednesday.
- Unchanged: palm desert [3]=Thu, rancho mirage [3,4]=Thu+Fri, palm springs [4]=Fri.
- A config map change only affects OFFERED days + the anchor the (manual, dry-run-first) `maint_regen` would propose. **No existing SO moves** (date_order is stored per-SO, never re-derived).

**★ THE _hemet_lock WEEKDAY-DERIVED SWALLOW TRAP** (scheduler.py `_hemet_lock`): it derives the locked run set as `{k for k,v in CITY_WEEKDAYS if hemet_wd in v}` — i.e. "every city sharing Hemet's weekday." This is correct ONLY when Hemet's weekday is EXCLUSIVE to the run. It bit us: DJ's first-considered "put Hemet ALSO on Wednesday" (both-Wednesday) would have made the lock SWALLOW the Coachella Wednesday cities (indio/la quinta/indian wells/cathedral city) and the two-way reverse lock (rank_days line ~2372 `if wd==hemet_wd and not is_hemet_cust: skip`) would strip Indian Wells & Cathedral City of their Thursday. The clean Tue↔Wed SWAP AVOIDS this because Wednesday stays single-cluster (Hemet-exclusive) — so `_hemet_lock` SELF-CORRECTS and needed NO code change. Left weekday-derived (surgical; DJ said "just swap"). **Latent future bug:** if a non-run city is ever put back on the Hemet weekday, harden `_hemet_lock` to an explicit `_HEMET_RUN = frozenset({'hemet','menifee','banning','beaumont'})` + relax the reverse lock to `... and hemet_wd not in usual`. (That exact fix was built + QC'd for the both-Wednesday fork, then dropped when DJ chose the swap.)

**Live-path note:** `_rank_days_new`/`_hemet_lock` is the NEW ranker, served to users only when `SCHED_UNIFIED=='on'`. That env var is UNSET → mode defaults to `shadow` → the LEGACY `_rank_days_at` serves live (line 1048: gates by each city's OWN CITY_WEEKDAYS list, no two-way lock, no cross-contamination). So any flip is clean on the live path; the swallow trap was only ever shadow-telemetry. See [[project_scheduling_proximity_morningfirst]].

**★ POSTPONED/CANCELED self-schedule page fix** (booking.py `_sched_ctx` + the `_SCHED_HTML` render guard):
- An SO with `x_studio_x_studio_workiz_status` in (postponed/canceled/cancelled) keeps its dead `date_order`. `_sched_ctx` now reads that status and BLANKS `when/day_key/time` so no dead date surfaces. (Done is NOT gated — Done self-schedule is the re-engagement flow.)
- **But blanking alone is not enough:** the client `render()` had no empty-day_key branch, and `proposedPast()` is false for an empty day_key → it still rendered the "That works ✓" card → tapping it booked an EMPTY date → `_sched_book('', ...)` → `strptime` ValueError → "Could not book" dead-end on the PRIMARY button. Fix (Audit-caught): render guard `if(proposedPast() || !(CTX && CTX.day_key)){ showDays(); return; }` routes any blanked/dateless SO straight to the day-picker. **REUSABLE RULE:** a dateless or date-blanked SO must route to the picker, never render a confirmable proposed-date card. Same engine lineage as [[project_sched_page_doublebook_and_overlap_guard]].

Links: [[project_scheduling_proximity_morningfirst]], [[project_city_service_weekday_map]], [[project_three_scheduling_engines]], [[feedback_money_adjacent_staging_risk_calibrated]], [[feedback_odoo_verify_content_not_status]], [[feedback_disable_pull_to_refresh]].
