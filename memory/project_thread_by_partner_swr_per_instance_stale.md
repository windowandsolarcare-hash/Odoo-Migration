---
name: project_thread_by_partner_swr_per_instance_stale
description: thread_by_partner SWR keys off per-instance _INBOX_MUT not shared inbox_sig → cross-instance stale thread reads; wsc_thread.js now has optimistic+persistent send-state as the client guard
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-23T21:01:31.278Z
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

**Server follow-up (recommended, NOT yet shipped as of 2026-12-23):** point thread_by_partner's SWR
`sig` at the shared `inbox_sig()` like the list cache, so a post-send read on any instance busts the
stale serve. It's an sms.py change — sequence it AFTER the phone-fields sms.py package clears QC (don't
stack two sms.py changes = collision class). **Why:** without it, cross-instance stale thread reads
recur on every Odoo-busy / load-balanced moment.

**Client guard (shipped 2026-12-23, wsc_thread.js):** the Texts sheet now has OPTIMISTIC + PERSISTENT
send-state — on send it writes a localStorage entry (keyed by PARTNER) and renders an instant
"Sending…"→"Sent · time"/"🌙 Queued"/"⚠ Failed—tap to retry" bubble; `render()` merges these AFTER the
server bubbles and drops each once the server thread shows a matching out-text (plain=exact body+15min
window; FLOW=fresh out-text in window, since a flow can transform the stored body). **How to apply:**
this makes the UX correct regardless of the server staleness above — a stale read can't make a sent
text vanish, and there's no duplicate once the server catches up. Covers the WSCThread overlay only
(job screen / Customer Brain / reeng / command), NOT the full-page v2_inbox thread (own send path).
Send-RELIABILITY (idem + status re-query + retry) is a separate earlier layer in wsc_send.js.
