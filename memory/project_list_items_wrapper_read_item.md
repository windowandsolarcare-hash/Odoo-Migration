---
name: project_list_items_wrapper_read_item
description: "feed list_items()/_get_card() return a WRAPPER {id,status,...,item:{...}} — read card fields off ['item'], not the wrapper; reading the wrapper silently yields None/{} (money-path bug class)"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-23T23:17:21.820Z
---

**Gotcha (money-path bug, found + fixed 2026-12-23):** `routers/owner/feed.py` `list_items()` returns each
card as a WRAPPER dict: `{id, status, snooze_until, updated, item:{...}}` (feed.py ~560). The actual card
FIELDS — `title`, `why_now`, `dollars`, `kind`, `draft` (incl. `draft.on_approve.payload`), `action`,
`source` — live UNDER `['item']`, NOT on the wrapper. `_get_card(so_id)` (specialist_paywatch.py) returns
that wrapper too (it matches on the wrapper's top-level `id`). **Reading a card field off the wrapper
returns None/{} silently — no error, just empty.**

**How it bit:** `_job_status_blocking` built the job-screen Approve from `card.get('draft')/title/dollars`
on the WRAPPER → `approve` payload was ALWAYS `{}` → client `pwApprove` fell back to `{so_id}` (no amount)
→ `/api/paywatch/record`'s `if not so_id or amount<=0` gate → **400 "so_id + amount required"**. DJ's Beth
$110 Approve 400'd 4× (nothing recorded). Latent since the 2026-12-22 job-screen paywatch surface — DJ
normally records from the HUD inline approve (a different render path), so the job-screen Approve path was
rarely hit until Beth's `kind:attention` routing card (no HUD inline approve) forced it.

**Fix (shipped, blessed bb412eee on base 200b9adc):** consumer-localized — in `_job_status_blocking`,
`it = card.get('item') or card`, then build `out['card']` from `it`. `_get_card` left unchanged (its only
caller is job_status; the `or card` keeps it safe if ever handed a bare item).

**How to apply / rule:** ANY consumer of `list_items()` or `_get_card()` that reads card fields MUST read
them off `entry['item']` (fall back `entry.get('item') or entry`), never the wrapper. When building a
money/approve payload from a card, ASSERT the amount is present before trusting it (an empty payload here
cost a silent 400 on every tap). See [[feedback_verify_collection_and_live_pipe]] (verify the PIPE/served
read against live data, not just the store) and the Build-A routing card [[project_thread_by_partner_swr_per_instance_stale]] (the card that exposed this).
