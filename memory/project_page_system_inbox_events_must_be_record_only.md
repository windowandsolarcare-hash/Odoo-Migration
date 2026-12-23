---
name: project_page_system_inbox_events_must_be_record_only
description: "Booking-page/system events threaded into the SMS inbox must be record-only (out/system, index=False), never a direction='in' customer inbound; actionable cards/classify/auto-reply must gate on source in (text,voicemail)."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-23T08:00:24.143Z
---

Shipped + live-verified 2026-12-22 (Specialists build, Lead QC). Root cause of the Linda Ron Officer (23026, SO 17279) misfire + the durable fix.

## The bug
`sms.append_inbox_event(...)` threads page/system events (booking-page "🔄 Rescheduled their appointment to X (via the booking page)" / "✅ Confirmed…", offer-link book result) into the customer's conversation. booking.py was calling it with `direction='in'` and the default `index=True`, so a SYSTEM/PAGE event:
- rendered as a **customer inbound bubble** (looked like the customer texted it), and
- wrote an actionable `wsc.inbox.labels` row (`label='reschedule'`) that the maint HUD cards derive from (`reminders._status_from_index`) → a spurious "Reschedule/cancel requests" card.
It did NOT trigger the auto-reply/offer-mint (that fires only off the real Twilio inbound webhook, `source='text'`), so no new offer was minted — a separate stale Nov-24 `conv['draft']` (offer 13b840ba13a3, expired) was the "✨ Suggested reply" DJ also saw.

## The rule / fix pattern
1. A page/system RESULT (the move/confirm already happened) is **record-only**: `source='system'`, `direction='out'`, `index=False` — same contract as `thread_reschedule_result`. Renders as the ".out.sys 📝 Note — not sent" bubble, writes no actionable label row, never escalates needs_reply. (Exception: a `confirmed` RESULT keeps `index=True` — out/system — so booking-page confirms stay in the maint "who's locked in" bucket; `confirmed` is non-actionable so it raises no card. A genuine REQUEST — "you set the exact time" — stays `source='page'`, index default, actionable: it really does need DJ.)
2. Actionable maint-card derivation (`_status_from_index`) gates `reschedule`/`cancel` on `source in ('text','voicemail')`; `confirmed` accepted from any source.
3. `api_inbox_classify` + the auto-reply only act on a genuine `text`/`voicemail` inbound.
4. A "✨ suggested reply" must validate its offer is LIVE before serving — `_gate_offer_draft` blanks `draft`/`draft_auto` on every serve path (cache-hit, ?c= miss, both thread_by_partner returns, auto_reply_cards) when `draft_auto.offer_id` is expired/booked/canceled/gone (`_offer_is_live`, fail-open). Needed because an offer expiring/booking does NOT bump the thread `last_ts` (same freshness gap `_fresh_label` closes for the contact name — see [[project_contact_rename_inbox_label_cluster_and_two_second_phone_fields]]).

## Why / how to apply
**Why:** anything threaded into the inbox that isn't a real customer message, if tagged `direction='in'`/`index=True`, masquerades as a customer and spuriously drives cards/classify. **This is a DISTINCT root cause from the Cheryl staff-outbound direction mis-tag** (`_is_dan_speaker`) — that one is about recognizing a staff OUTBOUND; this is page/system events written inbound-and-actionable by design. **How to apply:** when threading any non-text event into the inbox, make it record-only (out/system/index=False) unless it is a genuine customer action needing DJ; and gate every actionable consumer (cards/classify/auto-reply/needs_reply) on `source in ('text','voicemail')`.
