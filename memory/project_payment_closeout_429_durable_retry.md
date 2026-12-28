---
name: project_payment_closeout_429_durable_retry
description: Payment closeout (Done+snapshot+next-hold) now survives Odoo 429 + durable per-SO retry; next-hold never past-dated
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-28T22:41:15.538Z
---

**LIVE 2026-12-28 (dual-green, deploy a19e7f08).** Root cause of Sally Walsh SO 17492 "paid by check but never marked Done, no next 3-month hold": `finalize_payment` (routers/owner/payment_finalize.py) runs the shared closeout (mark `x_studio_x_studio_workiz_status='Done'` + roll gate/pricing snapshot to the property master + spawn next maintenance visit). Its FIRST `sale.order.read` had NO retry; a transient **Odoo 429** (a `myday/blocks_tasks` poll-flood) threw straight to the `except`, so the whole Done/snapshot/spawn block was skipped. The payment itself was already recorded (invoice posted + payment registered BEFORE finalize), so the job sat paid-but-open. `_execute_payment` logged `error_closeout` + returned "⚠ closeout needs retry" — but the only retry was the MANUAL `/owner/api/payment/finalize_retry`, so it silently stayed open.

**Fix (two layers):**
- **_retry429(fn,...)** helper in payment_finalize.py: 4-try backoff (0.6/1.2/2.4s), rides out a 429/rate-limit, RE-RAISES any non-429 unchanged. Wraps all 4 closeout Odoo touches (the so-read, Done-write, snapshot-write, next-visit spawn). Happy path byte-identical (+0 Odoo, success on first call). `odoo_rpc` raises `OdooBusy("Odoo rate-limited (429) on …")`; 503/unreachable DON'T match → re-raised → caught by the durable queue below.
- **Durable per-SO retry queue:** on `error_closeout`, `_enqueue_finalize_retry` sets a PER-SO config key `wsc.finalize.retry.<so_id>` (value=json: method/source/paid_full_hint/ts/attempts; blank `''` once drained; re-arms on a fresh failure). `drain_finalize_retry_q()` (search_read `wsc.finalize.retry.%`) re-runs `finalize_payment` (idempotent) until no error_closeout, then blanks the key; bumps attempts per-key; at 12 failed ticks (~1h) pushes DJ ONCE via `_push_money_card` then keeps retrying. Drained on `run_paywatch_tick` (specialist_paywatch.py) — the server-side APScheduler `*/5` cron `_scheduled_paywatch` (main.py:847, singleton-guarded), ABOVE the `if not aw: return` gate so it runs even when nothing is armed. **Per-SO keys (not one blob) to avoid a drain-vs-enqueue clobber race (Audit finding #1).** Enqueue ONLY on error_closeout (error_spawn/error_snapshot happen after Done; a re-run skips the Done-guarded block).

**Past-date guard** (new_job.py `create_next_maintenance_so`, shipped same package): next-visit date = completed job's date_order + frequency had NO guard, so a LATE closeout (the new auto-retry, or manual finalize_retry on backlog) spawned a PAST-dated hold. Now rolls forward by WHOLE cadence cycles (`_step`) until ≥ now(PT), preserving rhythm (capped loop). SINGLE-FREQUENCY path only; the opt-in cadence path (`_create_cadence_next`) early-returns above it and anchors forward via rank_days already.

**Open follow-ups (NOT shipped):** (a) a spawn that fails AFTER Done is written won't re-spawn on a finalize re-run (Done-guard skips it) — needs a spawn-specific retry or a next-visit-missing sweep. (b) No independent paid-but-open SCANNER — the queue is the only net; a periodic server-side sweep (state=sale + paid invoice + workiz_status!=Done → finalize_retry) would be the true belt-and-suspenders. Ties [[feedback_nothing_fails_silently]], the Odoo-429 throttle gotcha, and [[feedback_durable_watcher_not_session_cron]].
