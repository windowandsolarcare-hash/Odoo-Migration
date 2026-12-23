---
name: project_thread_resolver_false_no_phone_retry_sentinel
description: "Job-screen \"No phone number on file\" was a false negative under Odoo throttle — client ignored the server's retry sentinel; fixed 2026-12-23 (client dfc2112e + server 2fc0f238)."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-23T20:34:59.618Z
---

**The bug (live blocker, DJ at Jim Leal's job 2026-12-23):** the job-screen Texts sheet showed "No phone number on file for this customer" for a customer (Jim, partner 22991 / property 24113 / SO 17671) who plainly had a phone (5107145638) AND an active text thread. Signal-dependent — "came up a LOT" in the field.

**Root cause (TWO independent faults):**
1. **Client ignored the server retry sentinel.** `WSCThread.load()` (`static/owner/wsc_thread.js`) fetched `GET /owner/api/inbox/thread_by_partner`, read the JSON, set `NORM=(d&&d.norm)||''` and rendered. The 2026-12-22 server SWR hardening (`inbox_thread_by_partner` in `routers/owner/sms.py`) returns `{ok:false, retry:true, error:'Still loading — weak signal...'}` as a **200 JSON body** (not an exception) when Odoo is throttled and there's no last-good value. The client had **no branch for `retry:true`**, so it fell through to `NORM=''` → `render()` printed the hard-coded "No phone number on file." A transient throttle looked identical to a genuine no-phone. The abort/timeout *catch* path already showed a nice "weak signal, tap to retry" affordance; the cold-fail 200 never hit that catch.
2. **Server read only ONE phone field.** `_build_thread_by_partner` / `_partner_norms` read partner `phone` only. Real customer numbers also live on `x_studio_x_studio_second_phone` ("Second Phone") and `x_studio_secondary_phone` ("Secondary Phone") — see [[project_contact_rename_inbox_label_cluster_and_two_second_phone_fields]]. A customer whose number was only on a second field would get a genuine (but wrong) no-phone. The "comes up a lot" cohort (customers with no secondary *name*) overlapped this.

**The fixes (both verified LIVE 2026-12-23, deploy c44f6c3a):**
- **Client `dfc2112e`** (`wsc_thread.js` @ commit 4812d5b0): one surgical branch after `var d=await r.json();` — `if(d && d.retry===true){ show weak-signal "↻ Tap to retry"; return; }` before the `NORM=...` fallthrough. Genuine no-phone (`{ok:true,norm:''}`) and company-error (`{ok:false}` no retry) still fall through unchanged.
- **Server `2fc0f238`** (`sms.py` @ commit c44f6c3a): `_partner_norms` and `_build_thread_by_partner` now read all three phone fields `('phone','x_studio_x_studio_second_phone','x_studio_secondary_phone')` on both the partner and its parent, via a `_pick` first-non-empty helper. Number-on-`phone` (Jim's class) is byte-identical behavior.

**Why:** a hardened server that returns a *structured sentinel* instead of throwing only helps if every client branch honors the sentinel — a client written against the old "throws or returns norm" contract silently degrades the new graceful state into a false negative. Ties to [[feedback_verify_config_premise_before_building]] (verify the live contract a chain depends on) and the HUD "no phantom no-data under load" instinct.

**How to apply:** when a server endpoint gains a new transient/loading response shape, grep EVERY client consumer for a branch handling it before shipping — a missing branch doesn't error, it mis-renders. For any "no X on file" message, confirm the code distinguishes *lookup failed/throttled* from *looked up, genuinely empty*. For phone/contact reads specifically, always read all three fields on partner + parent.
