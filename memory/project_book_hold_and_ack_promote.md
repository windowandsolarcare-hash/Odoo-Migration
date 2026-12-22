---
name: project_book_hold_and_ack_promote
description: Book-a-hold button + ack/confirm-send auto-promotes a hold onto the schedule + reschedule/cancel reply reverts it to a hold (shipped 2026-12-21)
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-22T05:16:56.420Z
---

Shipped 2026-12-21 (DJ-approved via Dispatcher, Lead-blessed byte-QC + re-QC). Three linked changes so a maintenance HOLD moves onto the firm schedule deliberately and safely, and backs off if the customer declines. All reversible / money-neutral. Same overlap engine as [[project_sched_page_doublebook_and_overlap_guard]].

**Part 1 — "📅 Book this hold" button (v2_job, maintenance holds only).** New endpoint `POST /owner/api/schedule/book_hold` (routers/owner/scheduler.py) promotes a hold IN PLACE (draft/sent → sale/Scheduled) via the one mover `schedule_odoo_so(so_id, dt_pt, set_status=True)`. Body `{so_id, date?, time?}`: no date/time = keep the hold's current date_order; date+time = book the planner-picked slot. OVERLAP-GUARDED by `slot_free_probe` first — a conflict REFUSES (never substitutes), names the nearest firm job, and returns the day's open times. Guarded to a real hold only (state draft/sent + status Submitted/Postponed/blank); SYSTEM sends no text — the client chains `schedLaunch('confirm')` so DJ sends the confirmation himself. Client: `#book-hold-btn` (keep-current one-tap) + `#book-hold-pick` "Book a different day…" link (proactive planner in `_jobRsBookMode`), both in `_job_detail_panel.js` gated by `loadBookHoldState` (display gate; server re-checks). Distinct from the ⋯-menu 🔁 Reschedule, which routes a hold to `move_hold` (keeps it a hold, no promote).

**Part 2 — ack/confirm SEND now PROMOTES the hold.** In `send_maint_advance` (routers/owner/reminders.py): ONE overlap-gate at top (`_maint_promote_eval`) refuses the whole action (no text, no promote) on a conflict; ONE promote (`_maint_do_promote`) after a successful send, covering BOTH the ack branch AND the ≤10-days-out CONFIRM branch. A non-hold skips the gate entirely (byte-identical to before).

**Part 2 revert — reschedule/cancel reply un-books back to a hold (date kept).** `appt_reschedule` / `appt_cancel` (the common sink for ALL reply stages — advance + stage='confirm') and `appt_reschedule_pick` call `_maint_revert_to_hold` → `return_to_hold_core(so_id, skip_told_guard=True)`. For a customer pick, the job reverts to a hold while awaiting DJ approval; on approve, `do_reschedule`'s `schedule_odoo_so(set_status=True)` re-promotes to the picked day (single promote — the revert left it draft).

**Engine additions (both additive, default None = byte-identical for every existing caller).**
- `build_day_plan(..., probe_min=None)` and `availability_for_day(..., probe_min=None)`: when set, return `probe_free` = `_reachable(int(probe_min))` — exact-minute reachability for an ARBITRARY start, reusing the plan's own `_reachable` (true length + drive + buffer, finish-by-close + next-job spill). Judges an OFF-GRID hold time (e.g. 8:30, packed-from-morning) correctly; a fixed-grid-membership check would falsely reject it.
- `slot_free_probe(date_str, minute, exclude_so_id, new_dur)` = the ONE shared overlap probe (book_hold + ack-promote). Fail-CLOSED (free=False) on engine error. Excludes the hold itself so its own reserve isn't its own blocker.
- `return_to_hold_core(so_id, skip_told_guard=False)`: extracted from the `/api/schedule/return_to_hold` endpoint (now a thin wrapper, told-guard ON, `_http` maps the 500). `skip_told_guard=True` skips ONLY the "customer was told" guard; the Done / posted-invoice / payment guards + the cancel→draft→restore→safe-abort dance stay intact.

**Why:** DJ wanted a hold to become a real booking in one tap (overlap-safe, then send the confirmation himself), the heads-up/confirmation send to actually book the slot, and a decline to cleanly release it — no dead holds, no double-books.

**How to apply:** the ONE overlap engine for any "is this exact time bookable" question is `slot_free_probe` (or `build_day_plan(probe_min=...)`); never re-check reachability by grid membership. Any new "un-book a scheduled job" path reuses `return_to_hold_core`. Headless mutate testing of these is blocked by the `/owner/*` auth middleware (401s every path pre-routing) — it's a prod owner-auth boundary; run via Operator or confirm organically. See [[feedback_cant_headlessly_seed_is_security_feature]].

**E2E (Operator, owner-auth, 2026-12-21):** all three green on disposable non-contactable holds — book_hold pick→sale/Scheduled, same-slot book→refuse+named-firm-blocker, return_to_hold→draft/Submitted date kept. The keep-current branch (no date/time → resolve from date_order) is validated-by-equivalence (same slot_free_probe + schedule_odoo_so as the pick path), organic-confirm on DJ's first real keep-current book; the ack-send text leg is code+shared-path verified, organic-confirm on DJ's first real ack-send on a hold.

**PARKED (Lead 2026-12-21, non-blocking):** `slot_free_probe` names only a FIRM-job blocker (from build_day_plan's `schedule`); a draft-HOLD blocker shows generic "another reserved hold" because holds aren't in `schedule`. Naming the blocking hold would be a nicer refusal someday — low priority, the returned open-slots list already makes the refusal actionable. Also note: seeding a truly "empty" test day must exclude draft/Submitted HOLDS too (held_intervals reserves them), not just state sale/done — a sale/done-only emptiness check has a blind spot.
