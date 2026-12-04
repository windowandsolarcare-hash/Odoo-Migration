---
name: project_resolve_pid_formatted_phone
description: "Odoo ['phone','like','<bare 10 digits>'] is a %substring% match that MISSES formatted stored phones; resolve phone→partner on the normalized value"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-04T16:06:10.962Z
---

Odoo domain `['phone', 'like', '8183243749']` is a **substring (`%8183243749%`) match**. A phone stored FORMATTED — e.g. `(818) 324-3749`, `760-458-9647`, `951-388-8311`, `+1 760 235 8933` — does NOT contain the bare 10-digit run contiguously, so the match returns **nothing**. ~**20 of 1613** W&SC partner phones (1.2%) are stored formatted (the rest are bare/E.164 and happen to contain the digits, which is why this stayed latent).

**Confirmed instance (2026-12-04, Gordon Bunch):** `routers/owner/followups.py` `_resolve_pid(phone)` did `res.partner search [['phone','like', <10 bare digits>], ['company_id','in',[1,False]]]` → `pids[0]`. Gordon's partner 27346 stores `(818) 324-3749`, so the Inbox > Actions > "their current job" action (v2_inbox.html:605 → GET `/owner/api/followups/job_link?phone=<thread norm>` → `_resolve_pid`) popped **"No customer on file for this number."** NOT caused by that day's stale-inbox fix (different file; Gordon's record write_date Nov 30 predated the deploy).

**Fix (commit c310dd53):** keep the bare-digit `like` as a FAST PATH (unchanged, zero regression for the ~98.8%), and when it misses, fall back to `search_read ['phone','like', d[-4:]]` (the last 4 digits ARE contiguous in every US phone format) + the same company guard, then match in Python on the FULL normalized phone (`_norm_phone(stored) == d`) so parens/dashes/spaces are irrelevant. `_norm_phone` strips non-digits, drops a leading 1 on 11-digit, takes last 10.

**How to apply:** NEVER resolve phone→partner via a bare-digit `like` substring alone — it silently misses formatted stored phones. Use the last-4 candidate fetch + Python normalized compare (or any approach that normalizes both sides). The root-cause fix is in the resolver code; do NOT mass-rewrite the 20 stored phones (Odoo is record-of-truth; the code fix heals all at once). Company guard `['company_id','in',[1,False]]` still required (Rule 8). Related: `_resolve_pid` is reused by `_fill_booking_link` and other followups paths — fixing the resolver fixes them all. See [[feedback_root_cause_not_just_instance]].
