---
name: feedback_booking_not_done_until_customer_told
description: DJ 2026-12-20 — a booking/reschedule/price change is NOT done until the customer has been told; after any such change immediately PREPARE how DJ tells them + keep it open until DJ says sent
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-21T00:00:28.837Z
---

DJ standing rule, 2026-12-20 (via Dispatcher): **a booking, reschedule, or price decision is NOT done until the customer has been told.** After ANY schedule or price change for a customer, immediately PREPARE how DJ tells them — never send it yourself — and keep the item OPEN until DJ says it's been sent.

**The telling-path by case:**
- Near-term job → the job-screen **Send confirmation** button.
- Far-out job → the job-screen **Send acknowledgement** button.
- Anything else (free-form) → a **pre-filled thread link** (`v2_inbox.html?open=<partner_id>&draft=<encoded>`, see [[feedback_prefilled_thread_link_customer_texts]]).
DJ reviews + sends; a session NEVER sends it.

**Why:** Jim & Pat Hayner (Tue Dec 22 2:00 PM, SO 17879) were scheduled and closed out WITHOUT the customer being informed → DJ upset. A silent booking/reschedule/price change is not "done" — the customer not knowing is a failure even if the record is perfect.

**How to apply:**
- "Told the customer" is part of the definition of DONE for any customer schedule/price change. 
- The instant you (or DJ, or any flow) change a customer's booking/date/price, prepare the telling-path and surface it to DJ, and TRACK it as open until DJ confirms sent — don't let it silently close.
- Goes in the Operator + Dispatcher boot packs.

Ties to [[feedback_prefilled_thread_link_customer_texts]], [[feedback_dj_distrusts_hud_sends_texts_himself]], [[feedback_operator_job_writes_standing_approved]], [[feedback_acknowledgement_means_the_maint_headsup_flow]].
