---
name: project_hud_live_list_blank_malformed_card
description: "Why DJ's HUD can go BLANK (live_list total:0) — a malformed live card throws the swallowed build — plus the two feed.py guards and the per-instance SWR facts."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-16T19:11:53.485Z
---

**Symptom:** DJ's HUD shows empty — `/owner/api/feed/live_list` returns `ok:true, total:0` — while `/owner/api/feed/list` (the raw store) still has all cards. Data is intact; only the ASSEMBLED HUD view is blank. Intermittent. Diagnosed 2026-12-16 (Lead + Specialists).

**Root cause (the ONLY path to a genuine total:0):** a feed LIVE_PRODUCER *returns* (without throwing) a MALFORMED card — a non-dict, or a dict missing `'id'`. That bad element then throws the whole build in `routers/owner/feed.py _assemble_live_build` at `owned = {c['id'] for c in live ...}` / `_merge_live_card(c, raw.get(c['id']))` (KeyError/AttributeError). The exception bubbles up and is **swallowed by `_kick_live_refresh`'s `except: pass`**, so the build never caches → HUD blank, **and NO traceback in logs** (it's caught). Data-dependent/intermittent → self-heals when the producer next returns clean.

**Key discrimination (don't confuse two failure modes):**
- A producer that **throws** is caught inside `feed_live.live_cards_detailed` (`n_failed++`, returns `[]` for that producer) → only the LIVE_IDs get owned-stripped → `base` survives → build is ~20, **NOT blank**. So a throwing producer alone cannot blank the HUD.
- A producer that **returns a malformed card** is the blank path (throws in the build, outside the producer's try). This is the one to guard.
- CODE-verify disproved a plausible-but-wrong theory (terminal-card collapse): store had 409 entries but 33 live-eligible (new+seen), `list_items(include_done=False)` already excludes terminal, and the build returns ~20 on current data — it can only yield 0 by throwing.

**Two defenses now in feed.py (both shipped 2026-12-16):**
1. **POISON-GUARD** (blob 65ed4abf): never write a DEGRADED-empty build (`_n_fail>0 and not items`) to the SWR last-good; serve the prior non-empty last-good (refresh its freshness, no rebuild loop), or if none return empty UNCACHED so the next read retries. A genuine empty (`n_fail==0`) still caches.
2. **MALFORMED-CARD GUARD** (blob 92a89ed1): drop non-dict/id-less cards up front (before the `owned=` line), `_n_fail += len(_bad)`, and **print()** a breadcrumb naming the culprit: `[feed] dropped N malformed live card(s): [...]`. This is the root-cause TRAP — the next occurrence names the emitter.

**SWR cache facts (`_LIVE_CACHE` / `_LIVE_LASTGOOD`, module dicts in feed.py):**
- **PER-INSTANCE in-memory**, `numInstances=2` → both instances can poison independently. `_LIVE_LASTGOOD` has **no TTL**.
- `_bust_live_cache` COPIES `_LIVE_CACHE`→`_LIVE_LASTGOOD` then clears → a manual bust can **re-promote** a stale/empty value, and the LB picks which instance. **There is NO safe manual bust to unstick a blank HUD** — only a **deploy cold-start** wipes the poisoned in-memory SWR on both instances. See [[project_deploy_coldstart_first_open_loading]].
- The `prewarm` loop rebuilds feed per-instance, so after a cold-start it re-populates quickly (and will re-cache an empty if the build genuinely yields empty).

**Other facts confirmed here:**
- `/api/feed/live_list` response `counts.total` = number of items with `status != 'snoozed'` (snoozed are in `items` but excluded from total).
- **`print()` lands in Render app logs; `logging.info` is SUPPRESSED on this service** (a `DATEORDER_TRACE` logging.info line never appeared). Use `print()` for live diagnostics here. See [[feedback_compile_gate_before_push]] context.
- Pinned cards (`_load_pins`) are applied INSIDE the build (the pin branch runs on assembled items) → if the build throws, a pinned card never renders either, so **re-pinning is not a workaround** for a blank HUD; a bust/refresh can also RE-TRIGGER the throw. Fix the build first, then refresh/pin.
- Operational: rapid pin/bust reads during a deploy cold-start window made an intermittent blank look permanently "stuck" — distinguish cached-empty (poison) from re-derived-empty (throw) via a settled read on a fresh instance.
