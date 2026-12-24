---
name: project_paywatch_record_speed_429_no_bg_finalize
description: paywatch record is normally ~2-7s; the 45s was a 429 anomaly fixed by odoo_money_retry; DJ DROPPED backgrounding the finalize tail (silent half-closeout risk) — do NOT re-propose it; wrong-name Zelle = in-place HUD pick card
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-24T01:54:07.904Z
---

**Settled 2026-12-24 (record-speed thread).** Facts + decisions so this isn't re-litigated:

1. **A normal paywatch record (/api/paywatch/record → `_record_payment_blocking`) is ~2-7s** (invoice
   create+post → payment → reconcile → finalize). Confirmed from Odoo: Sheila (SO 17867, $100) recorded in
   ~5s, chatter `[Render/PayWatch]`. Beth's one-off **~45s was an Odoo 429 throttle anomaly**, NOT the
   normal profile.

2. **The 45s fix = `odoo_money_retry()` (shared.py), SHIPPED/LIVE.** A default-OFF thread-local context
   manager: inside `with odoo_money_retry():`, `odoo_rpc` RETRIES a 429 on the failing call with jittered
   exponential backoff, capped ~18s SHARED across the whole money sequence (one deadline, so a multi-call
   chain can't stack to minutes), then raises OdooBusy. OFF the flag = byte-identical (429 still fail-fast —
   the 2026-09-22 field-hang fix for reads is intact). `_record_payment_blocking` wraps its `_execute_payment`
   call in it. **To make any money write ride out a transient throttle, wrap it in `with odoo_money_retry():`.**
   Parked future-proof (Audit): the while-loop changed `odoo_rpc(retries=0)` to POST once (was zero times);
   zero live callers pass retries=0 — restore the old semantics next time odoo_rpc is touched.

3. **DJ DROPPED the "money-sync, background the finalize tail" split (B).** It was fully built then dropped.
   **Why (do NOT re-propose):** backgrounding finalize (Done / next visit / thank-you) in a daemon thread
   regressed closeout DURABILITY — (a) the bg finalize ran outside odoo_money_retry (429 fail-fast on the
   drop-prone part); (b) daemon death mid-tail → silent incomplete closeout; (c) `_reconcile_paywatch_cards`
   clears the card on *paid* WITHOUT re-running finalize → no auto-heal, human-tap-only recovery. Marginal
   speed (normal is already ~7s) vs a new silent-half-closeout mode → not worth it once the 429 fix landed.
   **Keep the finalize closeout SYNCHRONOUS inside `_execute_payment`.**

4. **Wrong-name Zelle (amount matched, payer name didn't) = an in-place HUD PICK card** (`kind:'routing_pick'`,
   `_submit_routing_card` + a v2_hud `card()` branch + `doPickRecord`), NOT a job-screen hop (that was the
   superseded Build-A approach DJ disliked). The card lists outstanding armed-unpaid customers
   (amount-match first) and DJ picks → records via the same /paywatch/record. SAFE = explicit pick (confirmed
   attribution), not a blind one-tap; the card has NO draft.on_approve so no render path can blind-record.
   See [[project_list_items_wrapper_read_item]] (the job-screen Approve money-path fix from the same thread).
