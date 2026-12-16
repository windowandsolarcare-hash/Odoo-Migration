---
name: project_hud_live_list_blank_malformed_card
description: "Why DJ's HUD can go BLANK (live_list total:0) — THREE distinct causes (Odoo-429-throttle slow build under the SWR cold-cap was the actual 2026-12-16 culprit; also a malformed live card, and a cached-empty poison) — plus the three feed.py guards, the ok:true-vs-500 diagnostic tell, and the per-instance SWR facts."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-16T19:39:03.452Z
---

**Symptom:** DJ's HUD shows empty — `/owner/api/feed/live_list` returns `ok:true, total:0` — while `/owner/api/feed/list` (the raw store) still has all cards. Data is intact; only the ASSEMBLED HUD view is blank. Intermittent. Diagnosed 2026-12-16 (Lead + Specialists).

**★ THE DECISIVE DIAGNOSTIC TELL:** `live_list` returns **`ok:true, total:0`** (not `ok:false`/HTTP 500). The endpoint has a try/except that returns 500 on a throw, so a 200+empty means the build **RETURNED empty, it did NOT throw**. That splits the causes: 500 = an assembly/producer THROW; 200+total:0 = the SWR served an empty/stale build (slow or stuck). Check this FIRST — it tells you which of the three causes you're looking at and stops you chasing a throw that isn't happening (burned ~an hour on 2026-12-16 theorizing throws before noticing it was ok:true).

**THREE distinct causes of a blank HUD (all real; don't assume it's the same one twice):**
1. **★ SLOW BUILD UNDER THE SWR COLD-CAP (the ACTUAL 2026-12-16 culprit).** Odoo rate-limits (`[odoo] busy/throttle: 429 ir.config_parameter.get_param` in Render logs) → the ~16-producer build (each doing Odoo calls at a 5s timeout) overshoots the SWR's **8s cold-cap** → reads return empty while the bg refresh runs; and the single-flight flag (`_LIVE_REFRESHING`, originally a set with **no timeout**) could WEDGE on a hung refresh → every later read skips refresh and serves the empty **persistently**. Returns `ok:true, total:0`. **Partly SELF-INFLICTED:** our own hour of repeated deploys → cold-starts → prewarm full-builds + many verification reads HAMMERED Odoo into throttling. **Cure = back off Odoo** (everyone stop reads/writes ~2-3 min) → Odoo recovers → a bg/prewarm build completes and caches → heals on its own. A deploy cold-start also clears a wedged single-flight. ⇒ **Lesson: pace debug activity (deploys/reads) against Odoo's rate limit; intensive churn induces the 429s that then blank the HUD.** See [[feedback_odoo_verify_content_not_status]] (Odoo 429 context) + [[feedback_sporadic_bugs_repeat_test]].
2. **MALFORMED LIVE CARD throws the build.** A feed LIVE_PRODUCER *returns* (without throwing) a non-dict or id-less card → throws `_assemble_live_build` at `owned = {c['id'] for c in live ...}` / `_merge_live_card(c, raw.get(c['id']))` → **swallowed by `_kick_live_refresh`'s `except: pass`** → never caches → blank, NO traceback, returns **500** (the throw). (Note 2026-12-16: this was GUARDED defensively but was NOT the observed culprit — the observed blank was cause #1. A *throwing* producer alone is caught by `live_cards_detailed` (n_fail++, base survives, build ~20, NOT blank); only a *returned* bad card reaches the build's unguarded `owned=` line.)
3. **CACHED-EMPTY POISON.** A degraded/empty build gets written to `_LIVE_LASTGOOD` and served as stuck-empty.

**Key discrimination (don't confuse two failure modes):**
- A producer that **throws** is caught inside `feed_live.live_cards_detailed` (`n_failed++`, returns `[]` for that producer) → only the LIVE_IDs get owned-stripped → `base` survives → build is ~20, **NOT blank**. So a throwing producer alone cannot blank the HUD.
- A producer that **returns a malformed card** is the blank path (throws in the build, outside the producer's try). This is the one to guard.
- CODE-verify disproved a plausible-but-wrong theory (terminal-card collapse): store had 409 entries but 33 live-eligible (new+seen), `list_items(include_done=False)` already excludes terminal, and the build returns ~20 on current data — it can only yield 0 by throwing.

**THREE defenses now in feed.py (all shipped 2026-12-16, in this order):**
1. **POISON-GUARD** (blob 65ed4abf): never write a DEGRADED-empty build (`_n_fail>0 and not items`) to the SWR last-good; serve the prior non-empty last-good (refresh its freshness, no rebuild loop), or if none return empty UNCACHED so the next read retries. A genuine empty (`n_fail==0`) still caches. (Addresses cause #3.)
2. **MALFORMED-CARD GUARD** (blob 92a89ed1): drop non-dict/id-less live cards up front (before the `owned=` line), `_n_fail += len(_bad)`, and **print()** a breadcrumb naming the culprit: `[feed] dropped N malformed live card(s): [...]`. The root-cause TRAP for cause #2 — the next occurrence names the emitter.
3. **★ SWR DURABLE FIX** (blob a401fdf6 → commit 9d5ea3d4) — the fix for cause #1: (a) **single-flight timeout** — `_LIVE_REFRESHING` set→dict `{_ck: start_epoch}` + `_LIVE_REFRESH_TIMEOUT=30s`; a refresh aged >30s is treated as stuck so a later load starts a fresh one; `finally` clears only OUR claim (`if _LIVE_REFRESHING.get(_ck)==_my_ts`) so a wedged thread can't clear a newer one. (b) **no-blank at the cap** — when the build exceeds the 8s cap and there's NO last-good (fresh instance), fall back to the raw `list_items` list instead of `[],[]` — a stale/unrefined HUD beats a blank one (best-effort; if it also 429s → `[]` as before). (c) **un-silenced** `_kick_live_refresh`'s swallow → now `print('[feed] live SWR refresh build FAILED: <traceback>')` (that `except: pass` is what hid this for an hour). Makes a deploy cold-start self-protecting (slow post-deploy build serves raw list, not blank).

**SWR cache facts (`_LIVE_CACHE` / `_LIVE_LASTGOOD`, module dicts in feed.py):**
- **PER-INSTANCE in-memory**, `numInstances=2` → both instances can poison independently. `_LIVE_LASTGOOD` has **no TTL**.
- `_bust_live_cache` COPIES `_LIVE_CACHE`→`_LIVE_LASTGOOD` then clears → a manual bust can **re-promote** a stale/empty value, and the LB picks which instance. **There is NO safe manual bust to unstick a blank HUD** — only a **deploy cold-start** wipes the poisoned in-memory SWR on both instances. See [[project_deploy_coldstart_first_open_loading]].
- The `prewarm` loop rebuilds feed per-instance, so after a cold-start it re-populates quickly (and will re-cache an empty if the build genuinely yields empty).

**Other facts confirmed here:**
- `/api/feed/live_list` response `counts.total` = number of items with `status != 'snoozed'` (snoozed are in `items` but excluded from total).
- **`print()` lands in Render app logs; `logging.info` is SUPPRESSED on this service** (a `DATEORDER_TRACE` logging.info line never appeared). Use `print()` for live diagnostics here. See [[feedback_compile_gate_before_push]] context.
- Pinned cards (`_load_pins`) are applied INSIDE the build (the pin branch runs on assembled items) → if the build throws, a pinned card never renders either, so **re-pinning is not a workaround** for a blank HUD; a bust/refresh can also RE-TRIGGER the throw. Fix the build first, then refresh/pin.
- Operational: rapid pin/bust reads during a deploy cold-start window made an intermittent blank look permanently "stuck" — distinguish cached-empty (poison) from re-derived-empty (throw) via a settled read on a fresh instance.
