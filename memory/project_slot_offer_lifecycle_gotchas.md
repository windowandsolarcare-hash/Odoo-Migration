---
name: project_slot_offer_lifecycle_gotchas
description: "slot_offers record_offer replace-in-place returns an existing offer's id (cancel-clobber trap); offer-page status rendering; where the offer store + sent ledger live"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-21T08:11:39.996Z
---

Slot-offer (reschedule/booking) lifecycle traps — found + fixed 2026-12-20/21 (Dianne Hourscht incident).

**record_offer (routers/owner/slot_offers.py) DEDUPES BY REPLACE-IN-PLACE and returns the EXISTING offer's id.** For an existing PENDING offer with the same `(partner_id, so_id)`, it overwrites that offer's slots/expiry and returns THAT id — it does NOT mint a new one. So a caller that then `clear_offer(returned_id, reason='canceled')` can cancel a LIVE, already-sent offer it never created.
- This bit `_auto_reschedule_offer` (routers/owner/sms.py): on an inbound "reschedule" it called record_offer (→ replace-in-place of DJ's manually-sent offer → returned that id), then its build-fail (sms.py ~2264) / lost-draft-race (~2310) cleanups `clear_offer(reason='canceled')` canceled the live offer.
- **FIX (2026-12-21):** `_auto_reschedule_offer` now BAILS (`return '', None`) at the top if a pending offer already exists for `(pid, so_id)`, so record_offer is only ever reached with no pre-existing offer → always mints a FRESH id → the cleanups can only cancel what that path just created. Caller gate holds: `('', None)` → `if offer_id:` skips clear_offer, empty draft = the normal needs-eyes path.
- **Store fingerprint of this clobber:** `status=='canceled'` AND `clear_reason=='canceled'`. Distinct from customer decline (`'declined'`), booking (`'booked'`), twin-of-booked (`'sibling_of_booked'`), DJ stray-hold clears. A 60-day scan found 6 — ALL never-sent (3 test rows + transient auto-drafts canceled within seconds/hours) → zero customer impact; the bug was latent.

**Offer page status rendering (_OFFER_HTML, routers/booking.py `load()`):** was routing ANY non-pending/non-booked status (incl. `'declined'`) through `expiredView` → "This offer has expired — released when the link wasn't used in time." FALSE for a decline (Dianne tapped "none of these — pick another day" and saw "expired"). Now: booked → "already booked"; declined/canceled → route to the SO-bound self-schedule page (see below) when reschedulable, else a reassuring `declinedView`, NEVER "expired"; expired → expiredView.

**Reschedule-decline self-serve = the SO-bound sched page, NOT the generic booking SPA.** `/book/sched/<make_sched_token(so_id)>` (`_SCHED_HTML`) reschedules the EXISTING SO in place via `schedule_odoo_so` (hold-aware, auto-confirms the self-pick, handles same-day siblings, no duplicate). Append `?pick=1` to open it straight on the day-PICKER (`showDays`) instead of the stale/possibly-PAST proposed `date_order` (whose confirm button would otherwise "confirm" a past day). The plain-partner-token booking SPA `/book/c/<make_token(pid)>` books a NEW job (duplicate risk) — do NOT use it for a reschedule-decline. Gate reschedulability with `_so_unschedulable(so_id)` (True if workiz_status in done/canceled); `_sched_book`→`schedule_odoo_so` RAISES for Done/posted-invoice (fails at confirm, not load), so only hand the client a sched_token when reschedulable.

**Where the data lives:** offer store = Odoo config-param `wsc.slot_offers` (JSON list; canceled/expired offers persist in it). "Was the offer SENT?" = PG table `wsc_msg_sent` on **wsc-memory-pillar** (MEMORY_DB_URL, instance dpg-danl5vqjnfac7390g8g0-a), idem `offer_sent:<offer_id>` (written by api_offers_send). The Odoo blob `wsc.msg.sent` is a write-only-when-PG-down fallback, so recent sends are in PG, not the blob.

See [[feedback_reconcile_approval_scope_to_live_data]] (SMS_DB_URL vs MEMORY_DB_URL stores).
