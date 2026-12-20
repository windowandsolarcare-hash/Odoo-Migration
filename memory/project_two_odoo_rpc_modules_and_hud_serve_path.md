---
name: project_two_odoo_rpc_modules_and_hud_serve_path
description: "TWO shadowed odoo_rpc functions exist (routers/owner/shared.py vs shared/odoo.py) — know which a file imports before touching it; and the HUD live_list 29s was synchronous Odoo on the SERVE path wrapped around an already-warm SWR cache, not a cold cache."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-20T20:36:02.104Z
---

**TWO odoo_rpc functions, NOT interchangeable (shadowed-duplicate trap — CLAUDE.md §route/function-shadowing):**
- `routers/owner/shared.py:158` `odoo_rpc(...)` — what the OWNER routers import (`from .shared import odoo_rpc`): feed.py, and most `routers/owner/*`. It has a HARD 5s httpx timeout + **429 fail-fast (no retry)** + one 0.5s retry on net/5xx (the 2026-09-22 threadpool-hang fix). As of 2026-12-20 it also takes optional `timeout=5, retries=2` params (DEFAULT-IDENTICAL: `range(retries)`/`timeout=timeout`/`_attempt < retries-1`; the 429 block untouched). Only callers that WANT fast-fail pass e.g. `timeout=3, retries=1`.
- `shared/odoo.py:10` `odoo_rpc(...)` — a DIFFERENT copy, imported by `routers/auth.py` and non-owner code. Also gained `timeout/retries` params (2026-12-18, default 30/3).

**The 12-18 blank-feed regression (the cost of confusing them):** a feed perf change added `timeout=`/`retries=` kwargs to feed's store reads, and the fix patched `shared/odoo.py` — but feed imports the OWNER `odoo_rpc` (routers/owner/shared.py), which at that moment had NO such params → `TypeError` on every feed store read → **HUD blank for everyone**. Lesson: before adding a param to `odoo_rpc` (or any shadowed helper), GREP the target file's import line to see WHICH module it binds. Don't assume `shared/odoo.py`.

**HUD live_list was 29s because of SYNCHRONOUS Odoo on the SERVE path — the cache was already warm:** `_prewarm_loop` (main.py:883-887) already rebuilds the feed (`_assemble_live_build` for both include_snoozed variants) every 300s per instance, so `_LIVE_LASTGOOD` IS populated. The 29s was NOT a cold cache — it was work wrapped AROUND the instant SWR serve: `api_feed_live_list` called `_hud_build_reap()` synchronously at the top (→ `clear_resolved_captures` + `_reap_paid_paywatch` = `_load` + sale.order read + account.move read), THEN `_assemble_live` → on stale/last-good ran `_apply_pins_at_serve` (`_load_pins` + `list_items`). ~5 serial Odoo calls × ~10.5s each (owner odoo_rpc's 5s timeout + 0.5 retry + 5s when Odoo is TIMING OUT) ≈ 29s, every serve, "not getting faster."

**Fix (2026-12-20, commits 75d296e3 shared.py / abf30848 feed.py / ee190867 jdp; verified 29s→~2.2s steady, data intact):**
- Move `_hud_build_reap()` OFF the live_list serve → into `_assemble_live_build` (runs in bg rebuild / prewarm / cold build; self-heal preserved, never blocks a serve). `/api/feed/list`'s own reap call left intact (out of scope).
- Fast-fail the `_apply_pins_at_serve` reads (`timeout=3, retries=1`) via the new owner odoo_rpc params + passthrough on feed `_load`/`_load_pins`/`list_items` (default 5/2 = identical).
- Did NOT add a prewarm (already exists — don't double it; it's the biggest IDLE Odoo-load lever, deferred to a separate relief deploy).
- so_history (jdp `_job_detail_panel.js` openJobById): wrapped the untimed `so_history` fetch in a 25s AbortController + unconditional `_detailState('err','⚠ Couldn't load — tap again')` → no more infinite spinner on a slow/new SO (Hayner 265103).

**Governing lesson:** on a sync-def FastAPI endpoint, any synchronous Odoo call on the serve path defeats an SWR cache — keep the serve path Odoo-free (serve last-good), push all Odoo into the single-flight bg build. Ties [[project_hud_pinned_lane_serve_time_merge]], [[project_hud_live_list_blank_malformed_card]], [[project_swr_cache_per_instance_roundrobin]].
