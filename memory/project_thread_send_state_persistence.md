---
name: project_thread_send_state_persistence
description: "Owner-sent texts didn't show in the thread (looked unsent) — cross-instance SWR stale read + no optimistic append. Fixed 2026-12-23 with localStorage persistent send-state bubbles on both text surfaces."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-23T21:57:00.692Z
---

**Symptom (Jim Leal, 2026-12-23):** DJ sent a Zelle/billing text from the job-screen Texts sheet; the send WENT THROUGH (recorded in the Odoo conv blob + Twilio) but the thread on DJ's screen still showed the previous day's message — looked like it never sent, risking a double-send.

**Two root causes:**
1. **No optimistic append.** All three send paths (`wsc_thread.js` FLOW/wscSend/raw fetch; `v2_inbox.html` sendReply/sendCompose) cleared the composer and relied on `await load()` — a REFETCH — to show the new message. Nothing was shown instantly.
2. **Cross-instance SWR stale read (the real culprit).** `GET /owner/api/inbox/thread_by_partner`'s builder `_build_thread_by_partner` (sms.py) has only an outer SWR cache keyed on the PER-INSTANCE `_INBOX_MUT`, NOT the shared `inbox_sig()` that the LIST cache uses. With 2 Render instances, a send on instance A doesn't bust instance B's thread cache → the post-send refetch (observed at 20:38:04, after the 20:37:37 write) was served a STALE pre-send snapshot by instance B. So even the refetch didn't show the sent text.

**The fix (shipped + verified LIVE 2026-12-23):** persistent optimistic send-state bubbles, client-side, on BOTH text surfaces:
- `static/owner/wsc_thread.js` (the overlay: job screen / Customer Brain / reeng / command) — blob `5e7a5f59` @ commit 715eb01b.
- `static/owner/v2_inbox.html` (the full-page inbox, `?open=`/`?c=` links) — blob `f734e3bd` @ commit b1eb4265.
- Mechanism: on send, `_pendAdd` a localStorage entry (keyed by PARTNER/norm; survives refresh per CLAUDE.md rule 12) → render instantly as "Sending…" → "Sent · h:mm" / "🌙 Queued" / "⚠ Failed — tap to retry". `render()` merges pending bubbles AFTER server bubbles and DROPS each once the server thread shows a matching out-text (PLAIN = exact body + 15-min window; FLOW = fresh out-text in window, since a flow can transform the body). So a stale SWR read can NEVER make a sent text vanish, and there's no dup once the server catches up. Two self-contained copies today; consolidate to a shared `wsc_pendstate.js` on the next touch of either file (rule-9 follow-up).

**Server root-cause fix (point `thread_by_partner` SWR at shared `inbox_sig()`) is PARKED as INERT:** `inbox_sig()` returns a shared value only when `pg_on()=True` (SMS_DB_URL set to a live value). pg_on is currently **False** — verified firsthand 2026-12-23: Jim's latest send lives in the ODOO `ir.config_parameter` conv blob (`wsc.sms.conv.5107145638`), i.e. the Odoo store is the live conv store, which only happens when SMS_DB_URL isn't driving a shared PG store. So the sig-parity fix would fall back to the per-instance key = identical to today = no-op. It only becomes relevant if DJ turns on the SMS Postgres store (infra decision). The client bubbles are the live fix meanwhile. See [[feedback_verify_config_premise_before_building]], [[project_thread_resolver_false_no_phone_retry_sentinel]].

**How to apply:** when "a thing the user did isn't showing up," suspect a cross-instance cache before a write failure — confirm the write landed (Odoo conv blob / logs) before calling it a send bug. Any owner-facing action whose confirmation the user must SEE needs an optimistic, localStorage-persisted UI state that reconciles against server truth, not a bare refetch.
