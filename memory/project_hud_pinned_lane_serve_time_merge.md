---
name: project_hud_pinned_lane_serve_time_merge
description: "HUD pinned cards only float if the pinned id is in the SERVED feed projection; the stale/last-good serve paths returned the cached snapshot as-is, so a freshly pinned/created card was invisible until a bg rebuild. Fixed with serve-time store-merge + re-tag."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-20T20:36:20.293Z
---

The HUD "Ready to send" pinned lane (ids in `wsc.feed.pins`, routers/owner/feed.py) floats a card ONLY if that pinned id is present in the SERVED live projection. `_assemble_live` has 4 serve exits: **fresh** (full build, partitioned) · **stale** (was served AS-IS) · **last-good** (was served AS-IS) · **cold** (raw-store fallback, already partitioned). `_pin_partition` (which pulls pinned cards + tags `item.pinned`) only ran in the full build + cold fallback — NOT on the stale/last-good serves.

**The bug (2026-12-18, Bonnie Martin):** `_save` (any feed write) AND `_save_pins` (pin/unpin) both call `_bust_live_cache()`, which clears `_LIVE_CACHE` but KEEPS `_LIVE_LASTGOOD` (and the cache is per-instance, numInstances=2). So after creating a card + pinning it, the next HUD serve falls to the **pre-change last-good snapshot, returned as-is** → the new pinned card isn't in it → never floats. A bg rebuild would include it, but under an Odoo-slow spell that rebuild lagged → HUD frozen without the card. Verified firsthand: `operator:reply-ready:23064` ("Reply to Bonnie Martin") was in `wsc.feed.items` status=new, created 16:50, AND in `wsc.feed.pins`, yet absent from the projection. NOT the owned-not-emitted auto-clear (operator STORED cards are never in `owned`, so never stripped), NOT terminal, NOT an orphan pin. `_save_pins` busting was NOT the gap (it already busts at feed.py:126) — the gap was bust-keeps-last-good + no serve-time re-float.

**The fix (commit 826bc4dd + shared/odoo.py d9e7cee1):** `_apply_pins_at_serve(items, include_done, include_snoozed)` now runs on the stale + last-good serve returns (fresh path untouched = still zero-Odoo). It (2) MERGES any pinned id missing from the served set straight from the store via `list_items` (the canonical filter — a done/snoozed pinned card stays hidden exactly as the normal list; an orphan pin with no stored card isn't found and drops), then (1) re-tags via `_pin_partition(items, _pins)` (pins passed through — one read). Fail-soft (any error → serve items untouched). Both store reads are **fast-fail (timeout=3, retries=1)** so they never re-introduce a throttle-hang on the serve path.

**CORRECTION (2026-12-20):** the serve-time merge's fast-fail reads use the OWNER `odoo_rpc` at `routers/owner/shared.py:158` (feed does `from .shared import odoo_rpc`), NOT `shared/odoo.py`. Confusing the two blanked the feed on 2026-12-18 (params were added to shared/odoo.py; feed imports the owner copy → TypeError). The owner odoo_rpc got `timeout=5, retries=2` params on 2026-12-20 (default-identical; 429 fail-fast untouched); feed `_load`/`_load_pins`/`list_items` pass them through and `_apply_pins_at_serve` fast-fails at `timeout=3, retries=1`. Also 2026-12-20: `_hud_build_reap()` was moved OFF the live_list serve into `_assemble_live_build` — the 29s serve was reap+merge Odoo wrapped around an already-warm SWR cache (29s→~2.2s). Full detail → [[project_two_odoo_rpc_modules_and_hud_serve_path]].

Ties: [[feedback_hud_cards_live_not_inbox]] (pins live-derived every render), [[feedback_dan_requested_cards_top_pinned_lane]], [[project_hud_live_list_blank_malformed_card]] (same `_LIVE_CACHE`/last-good per-instance mechanics), [[project_swr_cache_per_instance_roundrobin]].
