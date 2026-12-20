---
name: feedback_acknowledgement_means_the_maint_headsup_flow
description: "In WSC, \"acknowledgement\" = the Stage-0 maintenance HEADS-UP FLOW (branded add-to-calendar + \"I'll be there\" page) sent via the 📩 Send acknowledgement button / POST /api/maint/advance/send. NEVER a free-text note. \"Confirmation\" = the separate Stage-1 ~3-4-days-out text."
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-20T20:42:54.478Z
---

**DJ, 2026-12-20 (upset — he said "acknowledgement" for Oscar Arredondo and a free-text NOTE was written instead of the flow).** "Acknowledgement" is a SPECIFIC flow, not a generic word:

- **Acknowledgement = Stage-0 maintenance heads-up.** The branded page that lets the customer add the visit to their calendar and tap "Yes, I'll be there." Sent per-job via the **📩 Send acknowledgement** button on the job screen (v2_job.html `ackLaunch` → preview `send:false` → DJ-approved send) → reuses **POST /api/maint/advance/send** → reminders.py `send_maint_advance` → MAINT_TEMPLATE + calfeed.appt_link. (10-day gate: if the appt is ≤10 days out it auto-sends the CONFIRM instead.)
- **Confirmation = Stage-1**, ~3-4 days before the appt (MAINT_CONFIRM_TEMPLATE, "reply YES"). Different text, different page.
- **NEVER a free-text note.** When DJ (or anyone) says "send the acknowledgement," use the button/flow above — not a hand-written text and not a card note.

**Real cause of the 2026-12-20 miss (verified firsthand):** the ack button + flow EXIST and WORK on the job screen (v2_job.html:590 → /api/maint/advance/send; the v2_field→v2_job fold did NOT lose it). The gap was TERMINOLOGICAL — "acknowledgement" was interpreted generically ("an acknowledgement text") because the hard term→flow mapping lived only in buried project memories ([[project_send_acknowledgement_button]], [[project_maint_headsup_ack_combo]]), not as a standing rule, and the loose usage propagated through the chain (Lead's own card-recipe wording included). This rule makes the term map to the flow for every session.

**How to apply:** customer SEND stays DJ-approved + editable per send (preview via send:false first). Related: [[project_send_acknowledgement_button]] [[project_maint_headsup_ack_combo]] [[feedback_no_inventing_customer_lines_hud_confirm]] [[feedback_never_gate_text_on_ok_to_text]].
