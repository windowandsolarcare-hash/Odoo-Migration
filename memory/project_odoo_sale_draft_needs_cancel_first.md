---
name: project_odoo_sale_draft_needs_cancel_first
description: "Odoo sale.order can't go sale→draft via action_draft alone — must action_cancel first; verify state after any state-transition write"
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-21T08:16:43.415Z
---

**Odoo behavior (burned 2026-12-21, return_to_hold):** calling `action_draft` on a CONFIRMED sale order (`state='sale'`) is a NO-OP — Odoo will not move a confirmed order back to draft directly. You must `action_cancel` (sale→cancel) FIRST, then `action_draft` (cancel→draft). The canonical proven pattern is `routers/owner/brain.py:514-517`: `action_cancel` → `action_draft` → (edit) → `action_confirm`, snapshotting `date_order` first because `action_confirm` resets it to now().

**The incident:** `return_to_hold` (routers/owner/scheduler.py) called `action_draft` alone on a `sale` SO to un-schedule it back to a hold. The field write `workiz_status='Submitted'` landed, but `state` stayed `'sale'` → the job still showed on the day schedule, never reached the holds board. It reused brain.py's pattern but DROPPED the `action_cancel` (reuse-simplification). Lisa Scarpelli SO 17707 ended `sale`+`Submitted` (half-state). Fix: `action_cancel`→`action_draft`, then re-read state and only report success if `state=='draft'`; safe-abort (re-confirm + restore date) if it can't reach draft so a failure never strands the job in `cancel`/off-schedule.

**Why:** a confirmed-order state machine is draft→sent→sale→done/cancel; `action_draft` ("Set to Quotation") is only valid from `cancel` (or `sent`), not from `sale`.

**How to apply:** for any sale→draft ("un-confirm"/"return to hold"/"set to quotation") path, cancel-then-draft, snapshot+restore date_order, and ALWAYS re-read `state` to confirm the transition actually happened — a state-transition RPC can silently no-op. `(sale,Submitted)` is the stuck signature to scan for. QC lesson: byte-QC (adds-only/compile/guards) does NOT catch a no-op state transition — a state-changing endpoint must be happy-path RUN on a real/dummy record before it's blessed for live use (CODE-verify ≠ DATA/behavior-premise). See [[feedback_happy_path_e2e_before_dj]] and [[feedback_reuse_function_follow_full_logic]].
