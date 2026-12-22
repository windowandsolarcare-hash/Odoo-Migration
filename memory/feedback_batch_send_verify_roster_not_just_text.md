---
name: feedback_batch_send_verify_roster_not_just_text
description: "For a batch customer-send, QC the ROSTER (who's actually queued + sendable) firsthand, not just the message text/render — a correct template on an incomplete roster is still a miss."
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-22T21:06:37.886Z
---

★ For a BATCH customer-send (a "send all tomorrow's" card, a per-day override, any multi-recipient queue), QC the **ROSTER** firsthand — WHICH recipients are actually present + sendable (skip:false, correct body) in the LIVE queue — not just that the message text + render are correct. The roster is a SEPARATE failure axis from the message content.

**Why:** 2026-12-22 night-before (4 gated La Quinta jobs, custom guard-list wording). I verified the override param was DJ's exact text + the render was correct for all 4, and I gave DJ the GO + a link. But the page I pointed at (the maint-stage eve, `_maint_stage_rows('eve')`) was filtered on `maint_state ∈ (ok/sent)` and carried only 1 of the 4 (Beth); the other 3 (Sheila/Jim/Rik, regular confirmed jobs, blank maint_state) were absent — they lived on the UNIFIED `build_batch('eve')` surface. A correct template on a 1-of-4 roster: tapping Send-all would have texted only Beth and silently missed 3. The belt-and-suspenders Operator e2e (reading the live page) caught it before DJ sent; I retracted the GO.

**How to apply:** before releasing ANY batch send to DJ, have Operator (or a firsthand read) confirm the ACTUAL live queue: the COUNT, each intended recipient PRESENT + skip:false, and each body = the intended text. Verifying the stored template + a render-math check is necessary but NOT sufficient — it does not prove the roster. Also: when a feature touches "the night-before"/"send all", confirm WHICH surface carries all the intended jobs (there can be two — a maint-lifecycle one and a unified every-tomorrow one) and point DJ at the one that carries them all. Ties [[feedback_happy_path_e2e_before_dj]], [[feedback_verify_collection_and_live_pipe]], [[feedback_audit_stamp_confirm_firsthand]].
