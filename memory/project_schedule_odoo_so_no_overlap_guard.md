---
name: project_schedule_odoo_so_no_overlap_guard
description: schedule_odoo_so (the one scheduling chokepoint) has NO overlap/still-free guard — callers must pass a validated free slot
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-21T16:26:58.976Z
---

`schedule_odoo_so(so_id, dt_pt, set_status=False, thread=False)` in `routers/owner/scheduler.py` (~line 1168) is the SINGLE mover behind every scheduling path (voice reschedule, `/book/sched/<token>` customer self-schedule, `/api/schedule/reschedule`, set_slot, new_job, reactivation, reminders). Its only guards are: Done job, POSTED invoice, and past date_order. **It does NOT check that the target time is free / doesn't overlap another job** — it just writes `date_order`. So any caller that passes an unvalidated time books ON TOP of existing jobs with no error.

This bit the customer self-schedule page (`/book/sched`): `sched_days` used to offer a BLIND fixed time (`'09:00' if am_free else '13:00'`) — where `am_free` only meant "some morning slot is free," not that 9:00 itself was free — and `sched_confirm` → `_sched_book` → `schedule_odoo_so` wrote it with no recheck. A day with jobs at 8:00 + 9:30 but 11:00 free would be offered and booked at 9:00 on top. (Caught by Dispatcher 2026-12-21; verified live. It was LATENT — 0 customers hit it because nobody had used the "pick a different day" path, `wsc.sched.moved.*` empty — all page bookings to then were same-slot confirmations.)

**Fix (live 2026-12-21, commits scheduler 1f2ba589 / booking d30d0c9f):** `sched_days` now offers the REAL earliest-free morning + afternoon starts from the route engine (`_open_dates_for_city` → `_free_slots_dur(intervals, job_dur)`), sized to the SO's true length (`x_job_length_min`/`_job_block_min` via `_so_job_dur`), packed from morning; the client shows the time before booking; and `sched_confirm` re-validates the tapped slot against `availability_for_day(date, exclude_so_id=so_id, new_dur=<true len>)` on a MOVE. If the tapped slot filled since the offer it NEVER silently substitutes a different time (a morning-only customer must not be moved to an afternoon) — it refuses and re-prompts "that time was just taken" with fresh open times (DJ 2026-12-21); fail-OPEN only on a transient engine exception. `build_day_plan`/`availability_for_day`/`_free_slots_dur` gained a `new_dur=None` trailing param (None → byte-identical for all existing callers).

**Why:** the overlap guard lives in the OFFER/finder layer, not in the mover. Future code that books via `schedule_odoo_so` must itself supply a slot already validated free (duration- + hold-aware) — the mover will not protect you.

**How to apply:** before any new booking path calls `schedule_odoo_so`, compute the slot with the engine (`availability_for_day` / `_free_slots_dur`, passing `new_dur`/`job_dur` = the job's true length) and re-validate at write time; never pass a fixed/default time. Related: [[feedback_offer_slots_tight_from_morning]], [[feedback_verify_collection_and_live_pipe]].
