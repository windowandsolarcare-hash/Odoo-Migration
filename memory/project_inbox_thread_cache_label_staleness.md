---
name: project_inbox_thread_cache_label_staleness
description: "The ?c= inbox thread cache keys on last_ts, so a label-only conv write (rename) does NOT bust it; _conv_set only busts the LIST + ?open SWR"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-23T00:47:27.573Z
---

**The `?c=` inbox thread-open cache (`inbox_thread`, sms.py) is NOT invalidated by a label-only conv write.** A rename/relabel updates `conv['name']` but does NOT change `last_ts` (correct — the conv must not float in the inbox on a non-message write). The `?c=` hot-page cache (non-PG `_THREAD_CACHE`, PG `thread_cache`) keys freshness on a `last_ts`-based sig (`_shared_thread_sig` / `sms_store.thread_sig`), so a label-only write leaves the sig unchanged → a cached payload keeps serving the OLD contact name.

**Why it matters:** `_conv_set` bumps `_INBOX_MUT`, which DOES bust the inbox LIST cache and the `?open=` `thread_by_partner` SWR (sig=`_INBOX_MUT`, and its `name` comes from a fresh Odoo read anyway). So a naive "route the relabel through `_conv_set` and the thread cache invalidates" is only HALF true — the `?c=` cache is the gap. And the v2_inbox thread HEADER (`renderThread` → `tName`) renders `payload.conv.name`, and `?open=` resolves to a norm then calls `openThread(norm)` = the `?c=` endpoint — so BOTH surfaces render `conv.name` from the `?c=` payload.

**How to apply:** When a code path changes a conv's display name without adding a message (owner rename, auto-resolve relabel), the `?c=` cache must be refreshed separately. Fix shipped 2026-12-22 (Jim Hayner rename): `_fresh_label(payload, fresh_conv)` overwrites just `payload['conv']['name']` from the already-read fresh blob on every `?c=` cache HIT (zero extra cost, cross-instance under numInstances=2, patches the cached dict in place). Owner renames propagate via `relabel_partner_threads(pid, new_name)` (called from brain.py `api_customer_edit` on a name change) + the manual one-shot `GET /owner/api/inbox/relabel_partner?partner_id=&dry=`. Live store is Odoo-param (`pg_on()=False`). See [[feedback_verify_config_premise_before_building]], [[project_customer_edit_endpoint]].
