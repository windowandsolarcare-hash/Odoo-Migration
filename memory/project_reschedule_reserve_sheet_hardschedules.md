---
name: project_reschedule_reserve_sheet_hardschedules
description: "The \"Reschedule / Reserve\" sheet HARD-schedules (confirms the SO); it is NOT a soft hold — and the authoritative confirmed/awaiting badge store vs the chatter over-count."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-16T17:41:35.311Z
---

The Command Center "🔁 Reschedule / Reserve" sheet has exactly ONE button and it HARD-schedules — the word "Reserve" in the title is a UX trap. Verified firsthand 2026-12-16 (Lead) during the Jim Leal SO 264991 trace; code traced by Specialists.

**★ WHICH sheet is LIVE (dead-twin trap, verified firsthand 2026-12-16):** the reschedule sheet DJ actually uses is on the **job-detail screen `static/owner/v2_job.html`** (sheet markup ~:808, title :809) driven by **`static/owner/_job_detail_panel.js`** (`openJobRsModal` title ternary ~:36, `submitJobRs` POST → `/api/schedule/reschedule` ~:98). Confirmed by the Dec 14 log: DJ loaded `v2_job.html?open_so=17671` (Jim) right before the reschedule POST fired. The identical-looking sheet in `v2_command.html:369` (`openReschedule`) is a **DEAD TWIN** — `openReschedule` is definition-only (:1451), no live caller (archived caller in `_archive_v1/schedule_hub.html`); editing it changes nothing DJ sees. The `field.html` (/tech/field) and `v2_customers.html` sheets title just "🔁 Reschedule" (no "Reserve") — different audience, not the mislabel.
- The live sheet serves THREE modes via the ternary: dup ("📅 Next visit" → `/api/duplicate_job`), set-time (preDate → "🔁 Set the time" → reschedule), and plain ("🔁 Reschedule / Reserve" → reschedule). Only the PLAIN mode is the mislabel to fix.

**What the hard-book does** (`submitJobRs` → POST `/api/schedule/reschedule`):
- Endpoint `routers/owner/scheduler.py:1662` → `schedule_odoo_so(so_id, dt_pt, set_status=promote)`.
- `promote = cur_status.lower() in ('', 'submitted', 'postponed')` — so a maintenance "next job" still sitting as **Submitted** gets promoted.
- `schedule_odoo_so` (scheduler.py:~1209): if SO state in draft/sent → `action_confirm` (draft→"sale"), writes `date_order`, and if `set_status` → stamps `x_studio_x_studio_workiz_status='Scheduled'`.
- **Net: the instant you pick a day and tap, a Submitted maintenance job becomes a real, confirmed, on-the-calendar job.** No soft "hold" action exists on that control. The sheet subtext already says "it moves on the schedule" — only the title word "Reserve" is misleading.

**The REAL soft-hold is a different control:** `routers/owner/slot_offers.py` (header, line ~6: "It NEVER books a job, writes a sale.order, or texts anyone"). That is the offer-and-send-link / Reserve-&-send-link box — it parks tentative times and offers slots WITHOUT touching the job. DJ hit the hard control thinking it was this soft one.

**Root cause of the confusion:** a "hold"/"reserved date" DOES exist as a distinct state — a **Submitted/draft SO with a date_order**, shown on the Command Center calendar as a dashed-purple ghost row (see [[project_command_calendar_shows_holds]]; `/api/calendar_jobs` returns a separate `holds` list). The trap is that the "Reschedule / Reserve" sheet's one button **promotes that hold to a confirmed Scheduled job** (`promote = status in ('','submitted','postponed')`). So before the tap it was a legit hold; after, it's booked — and once promoted there's **no marker that it was MEANT to stay a hold**, so a batch of promoted holds looks identical to real bookings. Fix options surfaced to DJ (2026-12-16, awaiting his pick): (1) relabel/split the sheet so "Reserve" routes to the real soft-hold path (slot_offers, no promote); (2) add a true tentative-hold state / guard so the sheet can't silently promote a hold. NOTE when speccing: option 2 is partly present already (Submitted ghost rows) — the gap is a non-promoting "offer slots on a hold" action, not a brand-new state.

---

**Authoritative CONFIRMED vs AWAITING badge logic** (scheduler.py `api_sched_states`, :1575-1635) — use THIS, never a "confirm text was sent" proxy:
- **CONFIRMED (green badge)** = so_id has a non-empty `wsc.reminders.confirmed.<so>` OR `wsc.maint.confirmed.<so>` ir.config_parameter (customer replied YES, or booked via branded page). BOTH keys must be read — a maint-only confirm once rendered "NOT SENT" because the list read only the reminders key (DJ-hit bug 2026-09-08).
- **AWAITING (amber "SENT — NO REPLY")** = so_id in `wsc.reminders.awaiting` OR `wsc.maint.advance.awaiting` map, AND **not** in the confirmed set. reminders.py clears the awaiting entry the moment a YES lands.
- **QC lesson:** counting "a confirm/offer text was sent" (e.g. `[confirm_offer]` in Odoo chatter) is NOT the unconfirmed list — it never subtracts customers who later confirmed. It over-counts (burned 2026-12-16: a "5 unconfirmed" list wrongly included a customer who'd confirmed that morning; the bad pull also used a dead legacy key `wsc.confirm.<so>` that returns False for everyone instead of `wsc.reminders.confirmed`). The true live-unconfirmed list = awaiting-minus-confirmed, which is exactly the amber strips DJ already sees on his Command Center.
- **★ The awaiting store CANNOT represent "scheduled + texted + replied-but-not-a-yes."** reminders.py clears the awaiting entry on ANY inbound reply, not just a YES. So a customer who replies "out of town until Dec 22" (Jim Leal, 2026-12-16) drops OUT of awaiting without ever being confirmed — he shows in neither the green-confirmed set nor the amber-awaiting set, yet his slot is still live on the schedule. There is no stored state for this, which is why a stuck customer like Jim surfaces nowhere automatically. This is the same gap as the hold-vs-booked one and should be fixed with it. See [[feedback_lead_verify_causation_before_relaying_to_dj]] and [[feedback_reconcile_approval_scope_to_live_data]] — CODE-verify ≠ DATA-premise-verify.

"You're due"/"it's about time for your windows" = the **maintenance-due** reminder wording (reminders.py), reworded by the AI helper — NOT reactivation (that's lapsed/graveyard only).
