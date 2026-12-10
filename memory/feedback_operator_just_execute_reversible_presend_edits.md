---
name: feedback_operator_just_execute_reversible_presend_edits
description: "Operator — just DO reversible pre-send edits (held-text slots, offer edits) fast; don't stall asking."
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0d19b318-d54a-462d-88da-99ca90c2a3f2
  modified: 2026-12-10T14:51:19.735Z
---

DJ, 2026-12-10: On a live-ops edit routed through Dispatcher (remove a mistaken Monday 8:00 AM slot from Anthony Filippi's HELD text/offer), I laid out a 3-slot discrepancy and was about to ask Dispatcher which to keep. DJ: "Ok to do both. Not sure why you're asking. In the past you just did it and did not ask for permission. I just need it done quickly."

**Why:** These edits are benign, reversible, and PRE-SEND — the text sits in the hold queue (releases 8 AM PT), the offer isn't booked, the link isn't in the customer's hands yet, and DJ reviews the text before it sends anyway. Asking permission on them wastes his time and is slow when he's in the field.

**How to apply:** For reversible, pre-send, non-money, non-scheduled-job edits via the app's own endpoints — `/owner/api/offers/edit_slots`, `/owner/api/messaging/hold_edit`/`hold_cancel`, slot reserves — just EXECUTE, verify by read-back, then SHOW DJ the result (he reviews customer texts before send). Still surface a genuine DATA discrepancy in ONE line WHILE doing it, don't block on it. This is distinct from mutating a REAL customer's already-SCHEDULED job or order lines / moving money — those stay gated (see [[feedback_assistant_use_app_workflow_not_raw_api]] and the Tim Albert/Donna holds). Ties to [[feedback_confirmation_policy]] and [[feedback_escalate_to_dj_sparingly]].
