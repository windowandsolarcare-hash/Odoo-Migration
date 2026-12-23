---
name: project_thread_by_partner_swr_per_instance_stale
description: thread_by_partner SWR keys off per-instance _INBOX_MUT not shared inbox_sig → cross-instance stale thread reads; wsc_thread.js now has optimistic+persistent send-state as the client guard
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-23T21:34:38.124Z
---

**Root cause (found 2026-12-23, Jim Leal blocker forensics):** `/owner/api/inbox/thread_by_partner`
runs under `_swr.swr('tbp:%d', ..., ttl=15, cap=7, sig=_INBOX_MUT, ...)` (sms.py ~line 3483). `_INBOX_MUT`
is the **per-instance** in-process counter. The inbox LIST cache was already fixed (2026-12-14) to key
off the **shared, PG-derived** `sms_store.inbox_sig()` (sms.py ~3036) for cross-instance coherence —
but the thread_by_partner SWR was **not**. numInstances=2, so:

- A send (outbound `_conv_set`) bumps `_INBOX_MUT` on the instance that handled the POST (say A).
- A post-send `thread_by_partner` read that lands on instance B sees B's `_INBOX_MUT` UNCHANGED → SWR
  serves B's last-good (pre-send) snapshot → **the just-sent text is missing from the re-rendered thread.**

That is exactly the Jim Leal symptom: send recorded server-side (conv 5107145638 @20:37:37Z, paywatch
armed) but GET thread_by_partner @20:38:04 returned the pre-send snapshot. NOT a phone-resolution bug
(conv key resolved to the right norm). See [[project_texts_sheet_false_no_phone_retry_sentinel]].

**Server follow-up — HELD 2026-12-23, it's an INFRA item, not code (DJ's call):** the idea was to point
thread_by_partner's SWR `sig` at the shared `inbox_sig()` like the list cache. **But Lead confirmed
firsthand pg_on()=FALSE in prod** — Jim Leal's 20:37:37 send landed in the Odoo `ir.config_parameter`
conv blob (`wsc.sms.conv.5107145638`), i.e. the LEGACY Odoo conv store is live, SMS_DB_URL is NOT driving
a shared PG store → `inbox_sig()` returns None → the sig-parity fix would fall back to per-instance
`'L%d'%_INBOX_MUT` = **INERT** (no shared signal exists to fix cross-instance staleness at this layer).
This is the [[feedback_verify_config_premise_before_building]] trap — verified BEFORE building, so nothing
was shipped blind. **The real fix is infra: turn on the SMS PG conv store (set SMS_DB_URL to a live PG);**
DJ's call. Until then the **client optimistic/persistent bubbles in wsc_thread.js are the live fix** and
make the UX correct regardless. Note: the full-page `/api/inbox/thread?c=` path already uses the PG shared
`sms_thread_cache`/`built_sig` — also inert while pg_on=False, same infra dependency.

**Client guard (shipped 2026-12-23, wsc_thread.js):** the Texts sheet now has OPTIMISTIC + PERSISTENT
send-state — on send it writes a localStorage entry (keyed by PARTNER) and renders an instant
"Sending…"→"Sent · time"/"🌙 Queued"/"⚠ Failed—tap to retry" bubble; `render()` merges these AFTER the
server bubbles and drops each once the server thread shows a matching out-text (plain=exact body+15min
window; FLOW=fresh out-text in window, since a flow can transform the stored body). **How to apply:**
this makes the UX correct regardless of the server staleness above — a stale read can't make a sent
text vanish, and there's no duplicate once the server catches up. Covers the WSCThread overlay only
(job screen / Customer Brain / reeng / command), NOT the full-page v2_inbox thread (own send path).
Send-RELIABILITY (idem + status re-query + retry) is a separate earlier layer in wsc_send.js.

**Persistent send-state shipped on BOTH text surfaces (2026-12-23):** the optimistic/persistent
localStorage bubbles (Sending…→Sent·time/🌙Queued/⚠Failed-tap-retry, keyed `wsc_pend:<key>`, merged after
server bubbles + dropped on body+15min match) now live in wsc_thread.js (Texts sheet, keyed by PARTNER)
AND v2_inbox.html (full-page thread, keyed by norm — replaced the old transient `_echo` DOM echo). The two
are SELF-CONTAINED COPIES of the same approach. **PARKED follow-up (Lead tracking; do on the NEXT touch of
either file, don't re-touch fresh code just for this):** extract a shared `wsc_pendstate.js` both use
(rule-9). Two nits to fix in that extraction: (1) v2_inbox `_pbLive` has no flow-body-transform branch
(wsc_thread's does — only matters if a confirm ever transforms the body server-side → brief dup); (2) the
pending bubble uses `esc()` not linkify/renderBody (cosmetic on the transient bubble).
