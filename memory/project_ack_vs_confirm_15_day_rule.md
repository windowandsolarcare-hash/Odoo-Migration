---
name: project_ack_vs_confirm_15_day_rule
description: "DJ standing rule (2026-12-22) — customer \"I'll be there\" tap ≤15 days out = Confirmed (skip Stage-1 text); >15 days = Acknowledged (Stage-1 confirmation follows later)"
metadata:
  node_type: memory
  type: project
  originSessionId: 50c3f0f1-7139-4225-841d-cfe0e4699b31
  modified: 2026-12-22T20:29:46.235Z
---

DJ decided on 2026-12-22: the line between acknowledgement and confirmation is **15 days**.
- An appointment more than 15 days away: a customer's "I'll be there" tap on /appt/<token> = **Acknowledged**. The system later sends the Stage-1 confirmation as normal.
- 15 days or less away: the tap counts as **Confirmed**. Skip the Stage-1 confirmation text, since asking again isn't worthwhile.
- This replaces earlier thresholds (10 and 12 days were floated before). Make it one number everywhere.

**Why:** Before this, a tap only set Acknowledged and a second confirm text still went out. DJ found that redundant for near appointments.

**How to apply:** Build in reminders.py via Specialists, with Lead QC. Before the build lands, a tap still shows Acknowledged. Related: [[feedback_acknowledgement_means_the_maint_headsup_flow]], [[project_maint_stage0_advance]].
