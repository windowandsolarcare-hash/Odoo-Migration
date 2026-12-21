---
name: project_sched_page_doublebook_and_overlap_guard
description: Customer self-schedule page (/book/sched) double-booked because sched_days offered a blind 9/13 and the mover schedule_odoo_so has NO overlap guard; which availability engine is hold-aware.
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-21T16:32:07.080Z
---

The customer SELF-SCHEDULE page (`/book/sched/<token>`, booking.py `_SCHED_HTML` + `sched_days`/`sched_confirm`) had a latent double-booking bug — found by Dispatcher, verified firsthand by Lead, fixed + deployed 2026-12-21 (scheduler.py commit 1f2ba589, booking.py d30d0c9f).

**Root cause (two halves):**
1. `sched_days` (the "pick a different day" list) set the booked time to a BLIND `'09:00' if o.get('am_free') else '13:00'`. `am_free` means "SOME morning slot is free that day," NOT "9:00 is free" — so it offered/booked 9:00 even when 8:00+9:30 were taken and only 11:00 was open. It also hid the time from the customer until after booking.
2. `sched_confirm` → `_sched_book` → **`schedule_odoo_so` (scheduler.py) guards ONLY Done / posted-invoice / past-date — it has NO still-free / overlap re-check.** So a chosen slot books right on top of an existing job. This is the ONE chokepoint mover behind reschedule_job (voice), /book/sched, /api/schedule/reschedule, and set_slot — none of them re-validate freeness before calling it. **Any caller that books a user-chosen slot MUST revalidate freeness itself first.**
Latent only (0 `wsc.sched.moved.*` recorded) — no customer had tapped "pick a different day" yet.

**Fix pattern (the correct way to offer + book a real slot):**
- OFFER: `_open_dates_for_city` already computes duration-aware `free` start minutes per day via `_free_slots_dur` but discarded them. Now it exposes additive `am_start`/`pm_start` (earliest free AM/PM minute, gated on the post-flip am_free/pm_free), and `sched_days` offers a real Morning/Afternoon button per day carrying the true start. Zero extra Odoo calls (reuses the batch `_open_dates_for_city` already fetched).
- CONFIRM (MOVE only): before `_sched_book`, re-validate via `availability_for_day(date, None, None, exclude_so_id=so_id, new_dur=<SO true len>)`. If the tapped minute isn't in the live free list (slot filled OR whole day full) → **REFUSE, never silently substitute another slot** (a morning-only customer must not be moved to an afternoon they can't make — DJ 2026-12-21, commit 353d7c2b): return `{ok:False, retry:True, error:'That time was just taken — here are the latest open times.'}`; the client `book()` then calls `showDays(error)` to re-fetch FRESH real times for a clean re-pick. Fail-OPEN on a transient engine EXCEPTION only (books the tapped time; the chokepoint still guards Done/invoiced/past). Confirming the already-proposed slot (moved=False) needs no recheck (introduces no new slot). (Initial 2026-12-21 ship booked the next open slot same-half; refined same day to refuse-on-race per DJ.)

**Which availability engine to use (important):**
- `availability_for_day` / `build_day_plan` (scheduler.py) = the hold-aware + duration-aware + day-off-aware engine; folds `held_intervals_for_day` (offers + draft maint reserves) and supports `exclude_so_id` (so the SO being moved never blocks itself). USE THIS to revalidate a booking.
- `_job_fits_at` (scheduler.py) is FIRM-JOBS-ONLY — it does NOT fold holds. Don't use it as the freeness gate when holds matter.
- The NEW job's own length: both engines used a generic `SLOT_MIN` (90) proxy. Added an optional trailing `new_dur=None` to `build_day_plan`/`availability_for_day` (scheduler) and `new_dur`/`job_dur` to `_free_slots_dur`/`_open_dates_for_city` (booking) — `None` keeps the SLOT_MIN proxy (byte-identical for every existing caller incl. the main /book finder). Passing the SO's true `x_job_length_min` (fallback `_job_block_min`, via new helper `booking._so_job_dur`) closes the long-job tail edge (a >90-min job must finish by close AND not spill into the next job). Grid = `_all_slots()` = [480,570,660,750,840,930]; `free` is ascending so `am_start`=earliest open morning = DJ's pack-from-morning rule ([[feedback_offer_slots_tight_from_morning]]).

**Why:** a booking link that stacks a job on top of an existing one silently corrupts the day; and the single mover protecting against it did not exist. **How to apply:** never trust a client-chosen slot — revalidate against `availability_for_day` (hold-aware, exclude self) immediately before `schedule_odoo_so`, and offer REAL free times, never a fixed window default. Related: [[project_date_offering_doublebook_fix]] (the 2026-09 AI/reschedule-sheet path, different mechanism), [[project_scheduling_spacing_and_windows]] (the SLOT_MIN proxy + DESERT_DRIVE_MIN=20/SLOT_BUFFER_MIN=15), [[project_three_scheduling_engines]], [[project_sched_page_window_and_fit]].
