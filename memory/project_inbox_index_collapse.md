---
name: project_inbox_index_collapse
description: Inbox showed only ONE thread (Wayne) because wsc.sms.index collapsed to a single norm; blobs were intact — fix = rebuild from blobs + collapse-guard + /api/inbox/reindex
metadata:
  node_type: memory
  type: project
  originSessionId: 0c13ca66-cba4-46fa-a848-bc5d46668894
  modified: 2026-12-09T19:12:49.604Z
---

**2026-12-09 — "Inbox shows only Wayne" root cause + fix (routers/owner/sms.py).**

DJ reported the app Inbox (`v2_inbox.html`) showed ONLY Wayne Geringer's thread, no other customer.

**Root cause (confirmed by direct Odoo read):** the live inbox runs on the **Odoo store path** (`pg_on()` is False at runtime — `SMS_DB_URL` is effectively off/empty; the PG inbox store is currently rolled back). On the Odoo path the conversation list is driven by a single stored index param **`wsc.sms.index`** (a JSON list of norms), separate from the per-conversation blobs **`wsc.sms.conv.<norm>`**. That index had **collapsed to `["7609892466"]`** (Wayne = the most-recently-touched conv) while **all 475 `wsc.sms.conv.*` blobs + 475 `wsc.inbox.sum.*` summaries were fully INTACT**. `inbox_list` walks the index → only Wayne shown; `inbox_thread?c=<norm>` reads the blob directly → every other thread still opened fine (that asymmetry is THE diagnostic: on PG, index_get and conv_get hit the same table and can't diverge, so blob-opens-but-not-in-list ⟹ Odoo path with a clobbered index).

**Collapse mechanism:** `_touch()` rebuilds the index via `lst = [n for n in _index_get() if n != norm]; lst.insert(0,norm); _index_set(lst)`. `_index_get()` **fail-opens to `[]`** on any Odoo read error/empty param. One fail-open read during a `_touch` wrote a 1-entry index `[norm]` over the real ~475. Blobs are never touched by `_touch`, so no data is ever lost — only the ordering list.

**Fix shipped (Lead byte-QC GREEN, commit df85215d):**
1. `_rebuild_index_from_blobs()` — enumerates `wsc.sms.conv.*`, sorts by `last_ts` desc, writes `wsc.sms.index` DIRECT via `_pset` (bypasses `_index_set` → no recursion). Returns None on Odoo read-fail (leave index untouched).
2. `_index_set()` **COLLAPSE GUARD** (Odoo path): before persisting a `len(lst) <= 1` index, do ONE `search_count` of `wsc.sms.conv.%`; if >1 blobs exist, that write is the collapse signature → self-heal via `_rebuild_index_from_blobs()` + `return` instead of persisting. Only fires in the `<=1` case (never the hot path); a genuinely tiny inbox (0/1 blobs) persists normally.
3. `GET /api/inbox/reindex` (owner session OR CRON_SECRET, auth byte-identical to `backfill_links`) — one-time repair calling #1; PG path = no-op. Ran it post-deploy: index_before 1 → index_after ~475.

**How to apply:** if the inbox ever shows too few threads again, FIRST check `wsc.sms.index` len vs `wsc.sms.conv.*` count directly in Odoo (`ir.config_parameter get_param` / `search_count`, key file `C:/Users/dj/_odoo_key_val.txt`) — a tiny index over many blobs = this bug. Hit `GET /api/inbox/reindex` (owner cookie, no token) to repair. The guard now prevents re-collapse automatically. Note the wider issue: the PG inbox store (`SMS_DB_URL`) is currently OFF and a stale Sep-21 migration copy of `sms_conversations` lives in the `wsc-memory-pillar` DB (257 rows, frozen) — the real store is the 475 Odoo blobs. Re-enabling PG is a separate Lead/DJ decision. See [[feedback_data_location_odoo_vs_postgres]], [[project_tech_app_architecture]].
