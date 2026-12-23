---
name: project_texts_sheet_false_no_phone_retry_sentinel
description: "Texts sheet shows false \"No phone number on file\" when wsc_thread.js ignores the server's {retry:true} SWR throttle sentinel"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-23T19:34:28.963Z
---

**2026-12-23 (Jim Leal live blocker).** The job-screen 💬 Texts sheet showed "No phone number on file" for a
customer (Jim Leal, partner 22991 / property child 24113 / SO 264991) whose number (5107145638) WAS on the
`phone` field of both records.

Root cause was CLIENT-side, not phone-resolution logic. `/owner/api/inbox/thread_by_partner` runs its
3-5 Odoo-call resolve under `swr()`; the 2026-12-22 hardening made a transient Odoo throttle COLD-FAIL to the
sentinel `{ok:false, retry:true}` (NO `norm` key) instead of the old false `{norm:''}`. But `wsc_thread.js`
`load()` ignored the sentinel — it read `d.norm` (undefined → `NORM=''`) and called `render(d)`, whose empty
state keys purely off `!NORM` → printed "No phone number on file". The thrown-error "weak signal / tap to
retry" affordance only fires on a client fetch throw, never on the server's retry JSON (a 200). The zelle/venmo
recipient picker still showed "Jim" because its `recipients` come from the lighter so_id preview call
(_zelle_request_core), which succeeded while the heavy partner-resolve cold-failed at the same moment.

**Why:** "comes up a lot" = ANY Odoo-busy moment opening the Texts sheet surfaces a false no-phone; the `?c=<norm>`
direct-thread workaround bypasses the heavy resolve, which is why it always worked.

**How to apply:** in `wsc_thread.js` `load()`, honor the sentinel: `if(d && d.retry===true){ show the retry
affordance; return; }` BEFORE setting NORM. Key on `d.retry` ONLY — a genuine no-phone is `{ok:true, norm:''}`
and a hard company error is `{ok:false}` with no retry flag; leave both unchanged. Fix blob dfc2112e.

Second "comes up a lot" class, fixed same day (sms.py blob 2fc0f238): `thread_by_partner` (sms.py ~3487) and
`_partner_norms` (sms.py:3203) used to resolve the primary from `phone` + `x_studio_x_studio_second_phone`
only — never `x_studio_secondary_phone` — so a customer whose ONLY number lived in that field hit a GENUINE
false no-phone. Fix: both now read ALL THREE phone fields on partner AND parent (matching the `_PHF` set
relabel_partner_threads already uses, sms.py:560); _build_thread_by_partner falls back phone ->
x_studio_x_studio_second_phone -> x_studio_secondary_phone before declaring no-phone. Happy path (number on
`phone`) unchanged. Scope = partner + parent, NOT person->child traversal (relabel's cluster covers that).

Also verified dead same day: `_job_detail_panel.js` `_renderTexts`/`_txtNorm`/`sendTextReply` cluster (~2317-
2377) is UNREACHABLE — no caller, `_txtNorm` never assigned; the live job-screen Texts path is `openTexts()`
-> `WSCThread.open`. Don't "fix" it; candidate for deletion. See [[feedback_odoo_verify_content_not_status]]
and [[feedback_root_cause_not_just_instance]].
