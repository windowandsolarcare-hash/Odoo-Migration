---
name: project_nextvisit_type_by_line_content_not_label
description: "Seasonal next-visit Phase 1 (LIVE 2026-12-07, new_job.py commit 623ba7e6 + v2_nextvisit.html commit 0f12ec16). At pay-in-full close-out, a NON-blocking HUD card lets DJ pick the just-spawned maintenance job's next-visit DAY + visit TYPE (outside-only | inside+outside) instead of the Frequency-derived date. ★ KEY FACT: visit type MUST be detected by LINE CONTENT (product id), NEVER the SO job-type text label — SO 265085 proved the label is unreliable (billed $230 in+out but labeled 'Outside Windows and Screens'). Norm's in+out is a SINGLE combined product (pid 141 @ $230), not an outside line + a separate inside line."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-07T20:36:33.467Z
---

**What shipped (DJ-approved, Phase 1 of SEASONAL_NEXTVISIT_PLAN.md):** when `create_next_maintenance_so` (routers/owner/new_job.py) spawns the next maintenance job at pay-in-full, it now also emits a non-blocking system HUD feed card `nextvisit:<so_id>` ("Set <customer>'s next visit"). DJ taps it → picker page **GET /owner/nextvisit?so=<id>** (static/owner/v2_nextvisit.html) → he picks a month/exact-day + visit type → **POST /owner/api/nextvisit/set** writes `date_order` (PT→UTC) for THAT job only (replacing the Frequency date), clones the matched source job's lines, and sets the job-type label. **GET /owner/api/nextvisit/candidates?so_id=** is the read-only preview (shows the detected source job per type). If DJ skips the card, the job keeps its Frequency-derived date (the existing fallback) — the spawn path is byte-unchanged (additive, Rules 10/11).

**★ The non-obvious fact — detect visit type by LINE CONTENT, never the SO label.** The sale.order job-type text label (`x_studio_x_studio_x_studio_job_type`) is UNRELIABLE: SO 265085 (Norman Woodel, Dec 4) was billed the $230 in+out but its label still read "Outside Windows and Screens." So type is classified from the SERVICE LINES:
- **pid 141** = "Windows In & Out - Full Service" @ **$230** → in+out (a SINGLE combined product — there is NO separate "inside line" to isolate).
- **pid 103** = "Outside Windows And Screens" @ **$115** → outside-only.
- **pid 2** = "Tip" → ignored (never a type signal, never cloned forward).
- Line NAME ("in & out" / "full service" / "inside" ; "outside" w/o "inside") is a SECONDARY signal; in+out wins when both appear. (`_NV_INOUT_PID`/`_NV_OUTSIDE_PID`/`_NV_TIP_PID` + `_nv_line_type` in new_job.py.)

**★ The clone + the no-source truthful-label rule (prevents the 265085 bug class by construction).** Clone = `(5,0,0)` replace the spawned job's lines with the matched source job's non-tip priced lines verbatim + SET the label to the chosen type. Source = most-recent property job (`partner_shipping_id` OR `partner_id`) with `date_order <= now` (so future drafts like Norm's Jan-1 275094 and future spawns are excluded) whose LINE CONTENT matches the chosen type. **If there is NO prior job of the chosen type, never invent a price OR a stale label:** keep the job's current lines, set the label to match what the lines ACTUALLY are (truthful), change only the date, and return `no_source=true` so the picker tells DJ to price it by hand. ⇒ the code NEVER writes a label that disagrees with the lines — the exact 265085 failure mode, prevented by construction.

**Guardrails honored:** §9 (no customer send — draft job only), §10 (DJ picks the day; the picker date starts EMPTY, nothing AI-prefilled; month chips only jump the input), no money moves. Card = system feed (NOT the top pinned lane — that's for cards DJ asks for), idempotent (`feed.item_status` done/declined guard blocks re-emit), drops on save/dismiss. Lead firsthand byte-QC PASS; served-confirm = committed blobs byte-identical to the QC'd stage.

**How to apply:** any feature that must tell a W&SC window job's TYPE (outside-only vs inside+outside) reads the SERVICE LINE product id, not the job-type text label — the label drifts. in+out = pid 141 (one combined $230 product), outside = pid 103 ($115), tip = pid 2. When cloning a job forward, set the label to match the lines you actually copied, and never fabricate a price when there's no historical like-job to copy from.

**Phase 2 (DJ-approved, queued, NOT built):** a standing per-customer seasonal pattern (Norm first — monthly outside-only + in+out targeting 2nd-wk-Nov & last-wk-Apr) that PRE-FILLS the picker's target week + type but still waits for DJ to confirm the day (§10). Ties into the per-service cadence engine ([[project_cadence_engine]], opt-in `wsc.cadence.<pid>`). Related: [[project_customer_cadences]] (Norm monthly windows), [[feedback_no_ai_offered_dates_use_link]], [[feedback_display_implies_crud_parity]], [[feedback_audit_stamp_confirm_firsthand]]. Also unblocks a separate billed-job `set_service` LABEL-ONLY edit fix (queued) so Operator can correct a mislabel like 265085 through the app.
