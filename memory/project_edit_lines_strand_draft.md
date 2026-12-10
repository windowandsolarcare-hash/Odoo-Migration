---
name: project_edit_lines_strand_draft
description: "Editing a confirmed SO's line items can strand it in DRAFT off the schedule if the re-confirm step throws — save_job_lines_core cancel→draft→rebuild→confirm was non-atomic; fix = try/finally guaranteed re-confirm"
metadata:
  node_type: memory
  type: project
  originSessionId: 0c13ca66-cba4-46fa-a848-bc5d46668894
  modified: 2026-12-10T07:25:51.335Z
---

**2026-12-09 — "a live job auto-reset to draft and fell off the schedule" root cause + fix (routers/owner/brain.py `save_job_lines_core`).**

SO 265073 (Tim Albert, id 17821) went Sales Order→Cancelled→Quotation at 05:36 UTC and stayed in draft, so it dropped off the schedule (schedule gate = state in sale/done). Dispatcher flagged it looked programmatic (all app actions run as uid 2).

**Root cause (confirmed via `mail.tracking.value` on field_id 13094 Status):** the transitions were `Sales Order→Cancelled` (05:36:21), `Cancelled→Quotation` (05:36:22), then Untaxed/Total 0→275 (05:36:35, lines deleted+rebuilt) — and **no final `Quotation→Sales Order`**. That is the fingerprint of the app's **edit-job-lines** path, `save_job_lines_core` (behind owner `POST /api/job/lines` AND tech `/tech/api/job/lines` + tips — shared 1:1, no shadow). To change lines on a CONFIRMED SO (Odoo blocks line removal/product change on a confirmed order) it runs **action_cancel → action_draft → write(order_line [(5,0,0)]+rebuild) → action_confirm → restore date_order**. The final `action_confirm` THREW (transient Odoo 429/timeout — the dance stalled 13s mid-run at 05:36 vs ~2s for every other SO that ran it cleanly). The old code had the restore + "safety net" re-confirm sitting AFTER the dance as plain statements, so the exception propagated to the route's `except → 500` and **skipped the recovery entirely** → job stranded in draft. `date_order` was untouched (still Dec 11) because the confirm/restore never ran — consistent.

**Scope:** exactly ONE job. Swept ALL `Status (Sales Order)` tracking transitions since Dec 1 and reconstructed each SO's path: 7 SOs ran the cancel→draft dance, **6 recovered normally** (Cancelled→Quotation→Sales Order in ~2s), only 265073 was the casualty. The dance is common + reliable (e.g. SO 265090 Wayne ran it twice the same day, both fine). This was a rare transient, not a systemic trigger.

**Fix shipped (brain.py `save_job_lines_core`, 2026-12-09):** wrap the unconfirm→rebuild→reconfirm in `try:` and move the recovery into a guaranteed **`finally:`** — re-read state; if not in sale/done, `action_draft` first when state=='cancel', then `action_confirm`, then restore `date_order`; wrap that recovery in its own try/except so it never masks the original error. Happy path is byte-identical in behavior (same single state-read it already did; on success the finally is a no-op). Nothing removed. py_compile OK.

**How to apply:** any app flow that UNCONFIRMS an Odoo SO to edit it (cancel→draft) and then RE-CONFIRMS **must** guarantee the re-confirm in a `finally` (or equivalent), never as a plain trailing statement — a transient (429/timeout) on `write`/`action_confirm` otherwise strands a live/confirmed job in draft, silently off the schedule. The other cancel→draft→confirm sites that re-confirm: the Workiz-sync dance at `dashboard.py` ~L12456 and its twin `payments.py` ~L1641 (both Workiz-gated so effectively dormant post-retirement — but same latent pattern; harden if ever reactivated). To DETECT a recurrence: look for an SO in state `draft`/`cancel` whose `x_studio_x_studio_workiz_status` is a live status (Scheduled/Send Confirmation - Text/etc.), or sweep `mail.tracking.value` field_id=13094 for a `Cancelled→Quotation` with no following `Quotation→Sales Order`. See [[feedback_root_cause_not_just_instance]], [[feedback_odoo_verify_content_not_status]], [[feedback_sporadic_bugs_repeat_test]].
