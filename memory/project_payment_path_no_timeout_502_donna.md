---
name: project_payment_path_no_timeout_502_donna
description: "PARKED money-path reliability bug — DJ's payment (Donna SO 17831) 502'd but the write COMPLETED; the recycle ate the response (work-done/response-lost). Top fix = idempotent payment write so a retry can't double-record."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-16T21:43:52.582Z
---

Incident 2026-12-16 (~1:35–1:38 PM PT). DJ's payment for **SO 17831** (Donna) returned a **502**.

**CORRECTED root cause (Operator verified Donna's write firsthand — supersedes the first read that it "hung mid-write / no-timeout RPC"):** the payment did **NOT** hang. All four steps **COMPLETED** 1:35:38–1:38:04 PT — invoice → payment+reconcile → SO marked Done → next maintenance SO spawned. The payment path then took ~2.5 min of **serial Odoo calls** on a single worker, which saturated it so `/healthz` failed; Render **force-recycled** the instance at 1:38:32, and the recycle **ate the HTTP response**. So it's **work-done-but-response-lost**, not a failed/half write. No 429s. (On numInstances=2 the recycle also took ~half the fleet's capacity for ~3 min — see [[project_render_multiinstance_per_instance_cache]].)

**Fixes to design, RE-RANKED (Lead; spec after Donna + the L1/L2 rate ship — do NOT start mid-incident):**
1. **IDEMPOTENCY = top fix.** The write completed but the response was lost, so a user retry would **double-record** the payment. Add a dedupe guard keyed on **invoice/SO + amount** that **skips if already paid** — makes a lost-response retry safe. Same shape as the Stripe payment-intent guard already built.
2. **Keep the worker answering health checks during the long sequence.** The ~2.5 min saturated the single worker → healthz failed → forced recycle. Offload the heavy Odoo sequence off the event loop (threadpool) and/or **shrink it** (it's loaded with the same `config_parameter` blob tax the L1/L2 rate cut targets).
3. **Hard Odoo-RPC timeout = good hygiene but SECONDARY here** — the sequence completed, just slowly; a timeout wouldn't have helped this case (would've aborted a succeeding write). Still worth it everywhere so a genuinely hung socket can't freeze a worker.

The L1/L2 rate cut lowers Odoo load (fewer/faster calls in the sequence) but does **NOT** fix the double-record risk — idempotency does. Captured per [[feedback_park_writes_its_reason]]; ties to [[feedback_root_cause_not_just_instance]]. (Filename keeps the old "no_timeout" slug for link stability; the no-timeout framing above is SUPERSEDED — idempotency + healthz-during-sequence are the real fixes.)
