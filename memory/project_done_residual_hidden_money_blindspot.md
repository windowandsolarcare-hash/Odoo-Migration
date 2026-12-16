---
name: project_done_residual_hidden_money_blindspot
description: "Done jobs with amount_residual>0 (serviced but unpaid) are a hidden-money blind spot — they appear on NO current screen because the process model assumes Done-only-after-billing. Any surface must gate on residual, NOT payment_state."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-16T22:14:45.104Z
---

Found 2026-12-16 (Lead + Operator live read; the code half verified firsthand by Specialists). Chasing a "clean up Needs-Scheduling" request, the premise collapsed and the real issue surfaced.

**The blind spot:** a job that is `x_studio_x_studio_workiz_status == 'Done'` (service happened) but still has **`amount_residual > 0`** (customer never fully paid) appears on **NO current app surface**:
- Needs-Scheduling / `/api/scheduled_sos` (`_build_scheduled_sos`, dashboard.py) domain = `workiz_status IN ['Submitted','Postponed']` → Done is excluded on every scheduling surface (verified firsthand in code; the `_isSkipped` client guard, v2_command.html:663, also drops Done/paid/billing-awaiting).
- The billing process model (`specialist_billing.py:6-9`) assumes **Done-only-after-billing** — i.e. a job becomes Done *because* it was billed/paid (`_execute_payment` writes status Done + spawns the next maintenance SO). So nothing in the model expects a Done+unpaid job, and no net catches one.
Result: serviced-but-unpaid jobs silently fall through. Operator's live read 2026-12-16 = **6 jobs, ~$1,545** (a point-in-time count — it drifts; re-query before quoting).

**★ GATING RULE for any future "unpaid Done" surface — gate on `amount_residual > 0`, NOT on `payment_state`.** Migration-era paid invoices show `payment_state` in `in_payment` or `paid` with residual 0, and some are paid-but-unreconciled (reconciled by bank entry, zero `account.payment`) — gating on payment_state OVER-COUNTS them as unpaid. Residual is the honest signal. Ties to CLAUDE.md §"💳 PAYMENT LOOKUP", [[project_paid_without_payment_record]], and the two-senses-of-Done rule (service-happened vs paid-in-full).

**Status:** nothing built. DJ deciding among (1) build the new money-surface [Lead's rec], (2) reorganize the Needs-Scheduling list anyway, (3) both. Spec pends his pick. Relates to [[project_payment_path_no_timeout_502_donna]] (same money-path reliability theme).
