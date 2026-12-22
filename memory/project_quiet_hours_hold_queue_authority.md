---
name: project_quiet_hours_hold_queue_authority
description: "Quiet-hours texts are HELD in an Odoo-stored queue; read wsc.msg.holdqueue (or /owner/api/messaging/holds) for truth — never infer \"dropped\" from request-log absence (nearly caused a double-text 2026-12-22)."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-22T15:34:31.232Z
---

A customer text sent from the inbox thread during quiet hours is **HELD** in an outbound hold queue and releases at 8:00 AM PT — it is NOT sent immediately and is NOT dropped.

**Where the hold queue lives:** Odoo `ir.config_parameter`, key **`wsc.msg.holdqueue`** (a JSON list; each item `{to, name, partner_id, kind, idem (=client_msg_id), queued_at, release_at, status:'held'}`). ★ Lead CAN read this FIRSTHAND via Odoo RPC — no owner endpoint needed. The owner-walled views are `GET /owner/api/messaging/holds` + `/owner/api/messaging/quiet_status` (`quiet_now`, `held` count) — Operator reads those. The separate `wsc_msg_sent` "sent" ledger is in Postgres (**momscare-db** `dpg-daocj0btqb8s73eq8kt0-a`), which BLOCKS external connections (empty IP allowlist) → not readable via the Render MCP; do NOT weaken the allowlist to read it.

**THE BURN (2026-12-22, Dianne Hourscht partner 23002):** DJ sent a text ~7:06 AM PT; the thread showed no bubble and no "queued" note, so it looked failed. Two sessions (me included) concluded "DROPPED → resend" from the **absence of a `POST /owner/api/inbox/send` line in the Render request logs**. WRONG — and it nearly caused a customer double-text. A live read of the hold queue showed the text WAS queued (held, release 8 AM, idem c1e5b590). 
- **RULE: for "is this text queued/sent?", READ THE HOLD QUEUE (`wsc.msg.holdqueue` via Odoo, or the holds endpoint). Never infer send state from request-log presence/absence** — the Render MCP log method/path filters proved unreliable (silently returned empty for calls that definitely happened), and a held send's POST line may not surface. See [[feedback_lead_verify_causation_before_relaying_to_dj]].
- Before telling DJ to resend a possibly-queued text, read the hold queue first to rule out an existing copy (exactly-once). The extra check here caught the double-text.

**send_status is CORRECT (do not "fix" it):** `POST /owner/api/inbox/send_status` keyed by `client_msg_id` checks `is_held(idem)` against `wsc.msg.holdqueue` and returns `{queued:true, release_at}` for a held message (verified live: idem c1e5b590 → queued:true). An earlier "not-sent" was a WRONG-KEY query (hitting it as GET with partner_id, not POST with client_msg_id). The idem UUID lives only in DJ's localStorage (`wsc_cmid:<norm>:<bodyhash>`) and the hold's `idem` field — a server-side read without it misses.

**The real display gap = the CLIENT retry window:** the first send POST writes the hold, but under load/recycle the response is slow (15:06 logs showed 1.3–3.3s inbox merges); `wsc_send`'s ~2s transient re-query + retries give up BEFORE a clean held-read → surfaces a false "not sent" in the UI even though the message is held. Fix = lengthen `wsc_send`'s transient re-query window to cover a ~12–15s recycle AND always render the "🌙 Queued — sends at 8 AM" note once `is_held` reads true (+ the sendReply never-silent-return / try-finally hardening).

**Idempotency bounds double-text:** `wsc_send` uses a per-(thread,body) `client_msg_id` (localStorage). A same-body re-tap DEDUPS against the existing hold (`is_held` short-circuits → `{already:true,queued:true}`, no 2nd queue). This is why DJ's resend did NOT create a second Dianne hold. A duplicate needs an EDITED body (new bodyhash→new idem) or cleared localStorage. See [[feedback_never_gate_text_on_ok_to_text]], [[feedback_dj_distrusts_hud_sends_texts_himself]].

**★ Do NOT use the `quiet_pause` toggle to test the hold path.** `messaging.set_quiet_pause` = "SUSPEND quiet hours / text FREELY" and is GLOBAL (all customers) — flipping it ON makes sends FIRE immediately; it is NOT a force-hold toggle. To test holds, rely on NATURAL quiet hours (before 8 AM PT). Verified 2026-12-22: Operator correctly declined to flip it during the send-path e2e (exercised the messaging core via inbox/compose on fictitious 555s instead; a held msg can't seed a fresh reply-thread). Fix commits: wsc_send.js `2191f1fb` (retry window ~2s→~13s, `_backoffs=[600,1500,2500,3500,4500]`); v2_inbox.html `c2a601ee` (sendReply try/finally + unconfirmed wording).
