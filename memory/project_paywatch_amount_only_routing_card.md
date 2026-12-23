---
name: project_paywatch_amount_only_routing_card
description: "Zelle paid under a different name (amount matched, name didn't) → paywatch NEEDS-ROUTING card. As of 2026-12-23 it surfaces on the HUD top-pinned lane + the matched job screen (never auto-recorded), not My Day only."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-23T23:37:09.445Z
---

**Context (Beth Notair, 2026-12-23):** a $110 Zelle arrived from "MEYDENBAUER HOLDINGS LLC" (her LLC, not "Beth Notair"). Paywatch (`specialist_paywatch.py`) matched the $110 to Beth's one armed watch by AMOUNT but the payer NAME didn't match → tier-3 `NEEDS-ROUTING (amount-only, no name)`. It is NOT auto-attributed (the 2026-12-22 guard: amount-only coincidence wrongly carded Wayne's $350 as Eliza, Jose's $250 — amount alone is unreliable).

**The gap it exposed:** the old NEEDS-ROUTING card went to **My Day + a push ONLY**. DJ (on the HUD/job screen) never saw it and thought it failed silently. It did not — logs showed `carded=1` + `MYDAY-PUSH sent=1` — it just surfaced where he wasn't looking.

**Fix (LIVE 2026-12-23, `specialist_paywatch.py` blob `200b9adc` @ commit bb466b68):** when the amount matches exactly ONE armed watch, `_submit_routing_card(p, suggested)` surfaces that suggested customer on:
- the **HUD top-pinned lane** (adds the card id to `feed._load_pins/_save_pins`; `_pin_partition` floats it to "📌 Ready to send"), AND
- the **matched job screen** (card keyed `paywatch:<so_id>`; job open → `loadPayWatchState` → `GET /owner/api/paywatch/job_status` → `_get_card(so_id)` reads the card's `draft.on_approve.payload` → `_renderPayWatch` shows the Approve), plus My Day.
- Reuses the existing `/api/paywatch/record` (no new money path). Recording unpins it.

**MONEY-SAFETY — the guard is airtight by construction (verified firsthand):** the card is `kind:'attention'`, so it is **navigate-only in every HUD path** — never a one-tap record:
- `v2_hud.html card()` gates ALL approve rendering behind `kind==='approval'`; an attention card hits the `if(!isApp)` branch (no Approve button).
- `feed.py _group_hud_cards` (~line 514) carries `draft` onto a Money-group member ONLY when `mi.kind=='approval'` — so even if the pin fails and the card falls into the "Money" rollup, it has no draft → `canApprove` false → navigate-only.
- The Approve lives ONLY on the job screen, where DJ confirms with the customer/job in front of him. Never auto-recorded on a name mismatch.

**Gotcha — stale pre-fix cards keep their OLD link:** a card created before bb466b68 carries the old action `href=/static/owner/v2_customers.html` (Customer Brain) → tapping it is a dead end. The fix only applies to NEW cards. To rescue an existing one (e.g. Beth), one-time: `delete_item('paywatch_route:<oldhash>')` + remove its email msgid from `wsc.paywatch.processed` → the next paywatch tick re-cards it via the new path (confirm the amount is still the unique armed watch first). Surgical, reversible, no money move.

**FOLLOW-ON BUG — job-screen Approve sent NO amount → 400 (fixed `specialist_paywatch.py` blob `bb412eee` @ commit 76d1f941, 2026-12-23):** DJ tapped "✅ Approve & record" on Beth's job 4× → red "so_id + amount required", nothing recorded. Root cause: `_job_status_blocking` did `card = _get_card(so_id)` then read `card.get('draft'/'title'/'dollars')` — but `_get_card` returns the **`list_items` WRAPPER** `{id,status,snooze_until,updated,item:{...}}`; the card FIELDS live under `['item']`. So `approve = oa.get('payload')` was ALWAYS `{}` → client `pwApprove` fell back to `{so_id:soid}` with no amount → record endpoint (`if not so_id or amount<=0`) 400'd. This was latent for EVERY paywatch card since the 2026-12-22 job-screen surface (DJ records from the HUD inline Approve, which reads `_byId[id].item.draft` correctly); Beth's `kind:attention` card has NO HUD inline Approve, forcing the job-screen path and exposing it. Fix: `it = card.get('item') or card`, build `out['card']` from `it`. Verified end-to-end: DJ's Approve then recorded Beth's $110 (invoice INV/2026/02644 paid, residual $0, awaiting disarmed, single clean record).

**QC LESSON (my miss, 2026-12-23):** my first QC "verified" the card by reading the payload AT REST in `wsc.feed.items` — but the bug was that `job_status` READ it wrong (off the wrapper). Reading stored data proves the data, NOT that the serving endpoint returns it. For a money/approve path, verify the SERVED PIPE: hit the real endpoint, or (when it's auth-walled — don't bypass) replicate the endpoint's exact read against live data AND confirm the real action lands (here: the invoice actually paid). See [[feedback_verify_collection_and_live_pipe]], [[feedback_happy_path_e2e_before_dj]]. Also: never test a "paid" state with a substring match — `"paid" in "not_paid"` is a false positive.

**How to apply:** a paywatch/money card that "does nothing on tap" is almost always a STALE card with an old `action.href` — check when it was created vs the last paywatch deploy before assuming a code bug. Ties to [[feedback_dj_distrusts_hud_sends_texts_himself]] (DJ back on HUD 2026-12-23, wants these cards there), [[feedback_dan_requested_cards_top_pinned_lane]], [[project_thread_send_state_persistence]].
