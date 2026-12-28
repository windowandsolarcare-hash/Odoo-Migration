---
name: project_sched_state_reset_requested_loss
description: "api_sched_state reset-on-date-change silently wiped pending 'requested' day-requests on job-open; gated to 'accepted' only"
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-28T23:03:13.058Z
---

**LIVE FIX 2026-12-28 (dual-green, deploy a6e9b1d8).** `GET /owner/api/sched/state` (routers/owner/reminders.py, `api_sched_state` ~3249) — the job-detail button/banner state read — had a "reset-on-date-change" at ~3262: `if st.get('date_key') and _sched_day_key(so_id) != st['date_key']: set wsc.sched.<so>='{}' + clear confirm flags`. `_sched_day_key` reads the SO's `date_order` in PT. Intent (2026-08-06): a BOOKED job moved elsewhere → invalidate the stale offer/confirm so the 4-day confirm re-fires.

**The bug:** it NEVER excluded the `requested` state. A customer day-request stores `date_key` = the customer's FUTURE requested day, while the SO's `date_order` is still the OLD/Postponed day — so they differ BY DESIGN. Result: merely **OPENING the job** (which fires this GET) silently wiped a pending request to `'{}'` — no booking, no chatter — so it vanished from New-bookings + the HUD. Confirmed live: Bobbie SO 17412 (requested Feb 10, SO Postponed/Dec 30) cleared by `GET /api/sched/state?so_id=17412` at 2026-12-28T21:07:54Z when DJ opened her from the new New-booking tile.

**Fix:** gate the reset to `st.get('state')=='accepted'` ONLY (the sole state whose date_key is a firm booked day that SHOULD equal the SO date). `requested`/`sent` are never auto-reset — they clear only on a real book (approve_request / reschedule) or decline, all of which log chatter. Plus: when the `accepted` reset legitimately fires, `message_post` "↩ Offer/confirm reset — appointment day changed" (best-effort) so no clear is ever silent (DJ invariant). The 2026-08-06 booked-job-moved behavior is fully preserved (it IS the accepted state).

**Two durable lessons:**
1. **A GET that writes on read is a trap.** `api_sched_state` mutated Odoo as a side-effect of a page-load; a new UI entry point that opens the job turned a benign read into silent data loss.
2. **A new entry point can EXPOSE a latent downstream bug.** The New-booking tile (shipped earlier same day, [[project_newbooking_tile_counts_sched_requests]]) was correct, but by giving DJ a way to open a `requested` job it triggered this pre-existing reset. When adding an entry point to a record, check what READS it fires and whether any of them mutate state. Ties [[project_v2job_deeplink_boot_is_live_path]] (the tap target) and [[feedback_nothing_fails_silently]].

**Note:** `_sched_day_key` reading a Postponed SO's stale `date_order` is the same stale-date root that drove the "Postponed shows dead Dec 30" header fix — a Postponed SO keeps its original date_order; never treat it as the live scheduled day.
