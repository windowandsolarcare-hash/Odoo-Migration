---
name: project_inbox_thread_cache_label_staleness
description: "The ?c= inbox thread cache keys on last_ts, so a label-only conv write (rename) does NOT bust it; _conv_set only busts the LIST + ?open SWR"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-23T00:57:18.155Z
---

**The `?c=` inbox thread-open cache (`inbox_thread`, sms.py) is NOT invalidated by a label-only conv write.** A rename/relabel updates `conv['name']` but does NOT change `last_ts` (correct — the conv must not float in the inbox on a non-message write). The `?c=` hot-page cache (non-PG `_THREAD_CACHE`, PG `thread_cache`) keys freshness on a `last_ts`-based sig (`_shared_thread_sig` / `sms_store.thread_sig`), so a label-only write leaves the sig unchanged → a cached payload keeps serving the OLD contact name.

**Why it matters:** `_conv_set` bumps `_INBOX_MUT`, which DOES bust the inbox LIST cache and the `?open=` `thread_by_partner` SWR (sig=`_INBOX_MUT`, and its `name` comes from a fresh Odoo read anyway). So a naive "route the relabel through `_conv_set` and the thread cache invalidates" is only HALF true — the `?c=` cache is the gap. And the v2_inbox thread HEADER (`renderThread` → `tName`) renders `payload.conv.name`, and `?open=` resolves to a norm then calls `openThread(norm)` = the `?c=` endpoint — so BOTH surfaces render `conv.name` from the `?c=` payload.

**How to apply:** When a code path changes a conv's display name without adding a message (owner rename, auto-resolve relabel), the `?c=` cache must be refreshed separately. Fix shipped 2026-12-22 (Jim Hayner rename): `_fresh_label(payload, fresh_conv)` overwrites just `payload['conv']['name']` from the already-read fresh blob on every `?c=` cache HIT (zero extra cost, cross-instance under numInstances=2, patches the cached dict in place). Owner renames propagate via `relabel_partner_threads(pid, new_name)` (called from brain.py `api_customer_edit` on a name change) + the manual one-shot `GET /owner/api/inbox/relabel_partner?partner_id=&dry=`. Live store is Odoo-param (`pg_on()=False`). See [[feedback_verify_config_premise_before_building]], [[project_customer_edit_endpoint]].

**★ Resolving a contact's FULL inbox-thread set (Lead ground-truth QC, 2026-12-22).** A person's text threads are NOT reachable from just the renamed partner's two obvious phone fields. Two blind spots:
(1) **THREE phone fields exist**, not two: `phone`, `x_studio_x_studio_second_phone` (the double-studio one), AND `x_studio_secondary_phone` (single-studio; the spouse/second-contact field). Jim Hayner 23251 had phone=5093017040, `x_studio_x_studio_second_phone`=EMPTY, `x_studio_secondary_phone`=5093017038 — so reading only the double-studio field missed 7038 entirely.
(2) **A thread can be owned by a CHILD (property) record, not the person.** conv 5093017040 was owned by partner 24970 ("153 Yale Dr", a Property with parent_id=23251), not the person 23251. A `partner_id != renamed_pid` clobber guard wrongly skipped it.
Fix: `relabel_partner_threads` resolves the FAMILY CLUSTER = renamed partner + its `parent_id` + its children (`res.partner` where `parent_id==pid`), reads all three phone fields on every member for the norm set, and relabels a thread whose `conv.partner_id` is unset OR any id in the cluster (refuses only an owner OUTSIDE the cluster = a stranger on a shared/recycled number).
**★ `_partner_norms` (and thus `_merge_partner_thread` / the unified `?open` thread) has the SAME two blind spots** — it reads only `phone` + `x_studio_x_studio_second_phone`, no `x_studio_secondary_phone`, no child-property numbers — so Jim's 7038 relabels but does NOT merge into his one unified thread. Left unchanged this push (flag-only per Lead). OPEN for DJ: unify the two second-phone fields + widen the merge. See [[project_sms_thread_cache_per_instance_stale]], [[project_sms_inbox_placeholder_name_heal]].
