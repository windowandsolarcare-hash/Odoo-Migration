---
name: feedback_ask_dj_before_investigating_discrepancy
description: "DJ 2026-12-20 — when something differs from what we last knew (changed time/price/status), ASK DJ first before sending agents to investigate; only chase if he says it's wrong"
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-20T23:32:45.745Z
---

DJ standing rule, 2026-12-20 (via Dispatcher): **when something differs from what we last knew — a changed appointment time, a changed price, a changed status, any value that doesn't match our prior record — ASK DJ first ("is that accurate? did you change that?") BEFORE sending agents to investigate. Only chase/trace it if he says it's wrong.**

**Why:** DJ frequently makes changes himself in the app (re-dates a job, edits a price, flips a status) that look like anomalies to the fleet. Auto-launching an investigation burns agent time + tokens on a non-issue, and he's near his weekly budget. Concrete case that triggered this: 2026-12-20 Oscar SO 004520's time showed 8:00 AM when it was booked at 10:00; a full Operator trace was run — and it turned out to be DJ's OWN re-date via the owner reschedule endpoint (/owner/api/schedule/reschedule, owner-authed, ~4 min before his ack). The ack text even said 8:00, so the customer had correct info. The whole trace was avoidable by asking DJ first.

**How to apply:**
- On noticing a discrepancy (value ≠ our prior record), surface it to DJ as a quick one-line question ("Oscar shows 8:00 now, was 10:00 — did you change that / is that right?"), NOT a launched investigation.
- If he says it's his / expected → DROP it, no trace.
- If he says it's wrong → THEN investigate firsthand (chatter, Render access log, code path).
- A conflict/consequence you notice while doing already-authorized work (e.g. an overlap the change created) can still be flagged as an FYI — that's surfacing, not investigating.
- This is more specific than the general alert-bar rules: it governs DISCREPANCIES specifically.

Ties to [[feedback_escalate_to_dj_sparingly]], [[feedback_raise_bar_on_dj_alerts]], [[feedback_lead_verify_causation_before_relaying_to_dj]], [[feedback_dj_distrusts_hud_sends_texts_himself]].
