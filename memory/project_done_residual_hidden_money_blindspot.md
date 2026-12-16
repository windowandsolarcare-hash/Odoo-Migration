---
name: project_done_residual_hidden_money_blindspot
description: "Two hidden-money gaps on Done jobs — (A) Done + amount_residual>0 = billed-but-unpaid, (B) Done + invoice_status=='to invoice' = serviced-but-NEVER-invoiced. Both invisible (process model assumes Done-only-after-billing). A money surface may want both lanes; gate the unpaid lane on residual, NOT payment_state."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-16T22:17:30.578Z
---

Found 2026-12-16 (Lead + Operator live read; the code half verified firsthand by Specialists). Chasing a "clean up Needs-Scheduling" request, the premise collapsed and the real issue surfaced.

**The blind spot:** a job that is `x_studio_x_studio_workiz_status == 'Done'` (service happened) but still has **`amount_residual > 0`** (customer never fully paid) appears on **NO current app surface**:
- Needs-Scheduling / `/api/scheduled_sos` (`_build_scheduled_sos`, dashboard.py) domain = `workiz_status IN ['Submitted','Postponed']` → Done is excluded on every scheduling surface (verified firsthand in code; the `_isSkipped` client guard, v2_command.html:663, also drops Done/paid/billing-awaiting).
- The billing process model (`specialist_billing.py:6-9`) assumes **Done-only-after-billing** — i.e. a job becomes Done *because* it was billed/paid (`_execute_payment` writes status Done + spawns the next maintenance SO). So nothing in the model expects a Done+unpaid job, and no net catches one.
Result: serviced-but-unpaid jobs silently fall through. Operator's live read 2026-12-16 = **6 jobs, ~$1,545** (a point-in-time count — it drifts; re-query before quoting).

**TWO DISTINCT GAPS (a money surface may want both as separate lanes — Lead):**
- **(A) billed-but-UNPAID:** Done + `amount_residual > 0`. Operator live 2026-12-16 = ~6 jobs ~$1,545. Gate on residual (see rule below).
- **(B) serviced-but-NEVER-INVOICED:** Done + `invoice_status == 'to invoice'`. Operator live 2026-12-16 = ~46 jobs. A different gap from (A) — the service happened but no invoice was ever raised, so there's no residual to catch it. (All counts point-in-time — re-query before quoting.)

**NEEDS-SCHEDULING UNIVERSE (recorded so no one re-derives it — the DOMAIN is durable code, the counts are point-in-time):** `_build_scheduled_sos` (dashboard.py:10338) = `workiz_status IN ['Submitted','Postponed']` + `state != 'cancel'` + `company_id = 1`; the **overdue** tab adds `date_order IN [today-365d, today-start)` + `job_type NOT IN ['Reactivation Lead','Personal Time','Quote','Touch up']` + `job_type != False`; the **upcoming** tab adds `date_order >= today-start`; then Python drops test-names / snoozed / DNC. The client's `skipped` lane is a SEPARATE `detect_skipped` scan (calendar_jobs past-90d, `_isSkipped`). Observed 2026-12-16: DJ's on-screen ~139 = scheduled_sos ~113 (≈46 overdue-Submitted + 28 Postponed + 39 upcoming) + ~25 skipped. (An earlier Audit 138/4-category breakdown was stale — "never-dated=0" because Odoo always seeds `date_order`.)

**★ GATING RULE for any future "unpaid Done" surface — gate on `amount_residual > 0`, NOT on `payment_state`.** Migration-era paid invoices show `payment_state` in `in_payment` or `paid` with residual 0, and some are paid-but-unreconciled (reconciled by bank entry, zero `account.payment`) — gating on payment_state OVER-COUNTS them as unpaid. Residual is the honest signal. Ties to CLAUDE.md §"💳 PAYMENT LOOKUP", [[project_paid_without_payment_record]], and the two-senses-of-Done rule (service-happened vs paid-in-full).

**Status:** nothing built. DJ deciding among (1) build the new money-surface [Lead's rec], (2) reorganize the Needs-Scheduling list anyway, (3) both. Spec pends his pick. Relates to [[project_payment_path_no_timeout_502_donna]] (same money-path reliability theme).
