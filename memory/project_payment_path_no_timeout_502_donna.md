---
name: project_payment_path_no_timeout_502_donna
description: "PARKED money-path reliability bug — a payment-path Odoo RPC hung with no timeout, froze the whole web instance ~3min, 502'd DJ's payment (Donna, SO 17831). Needs hard RPC timeout + idempotent payment write."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-16T21:42:47.902Z
---

Incident 2026-12-16 (~1:35–1:38 PM PT), reported by Lead from a firsthand Render-log read (NOT independently verified by Specialists yet). DJ's payment for **SO 17831** (Donna) returned a **502**. Root cause per logs: web instance `svbv2`'s worker **hung ~3 minutes** (1:35:28–1:38:32 PM) — served no `/healthz` and no requests the entire time — until Render force-recycled the unresponsive instance. **No 429s** in that window, so this is NOT the rate-throttle class; a payment-path Odoo RPC **blocked with no timeout**, which (a) hung the payment itself and (b) took the whole instance's health down, killing every other request on it for 3 min.

**Two fixes to design (Lead will spec after Donna + the L1/L2 rate ship — do NOT start mid-incident):**
1. **Hard timeout on Odoo RPCs on the critical money path (ideally everywhere)** so a hung Odoo socket can't block a worker indefinitely. Server-side analogue of the phone fetch-timeout rule ([[feedback_phone_edge_cases]] territory).
2. **Payment write must be idempotent/atomic** so an interrupt can't half-apply and a retry can't double-record — key it like the Stripe payment-intent guard already built.

The L1/L2 rate cut lowers Odoo load so a hang is *less likely*, but does **NOT** fix this — a single hung connection still freezes the worker.

**OPEN QUESTION to resolve when the work starts (don't chase now):** my earlier Jim/scheduler trace had the shared `odoo_rpc` (shared.py) at `timeout=5s` raising `OdooBusy`. A 3-min hang means the money path (`_execute_payment` / its RPC) is NOT going through that 5s wrapper — find which RPC path the payment write uses (likely a raw `requests`/no-timeout call, or the known `odoo_rpc-in-async` event-loop-block class flagged in AGENT_MAIL re the "daytime 502 freeze" + the 625-call refactor). Relates to [[project_render_multiinstance_per_instance_cache]] (one bad instance = half of numInstances=2 down). Captured per [[feedback_park_writes_its_reason]].
