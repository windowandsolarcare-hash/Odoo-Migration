---
name: feedback_post_qc_edit_resurface_delta
description: "A post-QC edit (even a trivial nit the reviewer waved through) must be re-surfaced as an explicit 1-line delta for a 2-sec re-QC; never report the changed blob as '== blessed' — blessed names the EXACT blob QC'd"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-08T04:41:47.097Z
---

When the QC reviewer (Lead) has BLESSED an exact blob, any edit I make AFTER that bless — **including a trivial nit the reviewer explicitly waved through** ("drop the unused import whenever") — produces a DIFFERENT blob that was never QC'd. I must re-surface that change as an explicit, tiny delta ("blessed X minus the 2 unused imports = new blob Y, 1-line diff, 2-sec re-check?") and let the reviewer re-bless the new blob, rather than fold it in silently and later report the deployed artifact as "== blessed."

**Why:** "blessed" is a claim about a specific blob sha, not about intent. 2026-12-07: Lead blessed `drive_time.py` at blob `cea6b9c6` and noted a drop-whenever nit (unused `json`/`datetime`). I dropped them → `c19c5296`, re-staged, but at DEPLOY reported both files as "== blessed shas." scheduler was exact (`f786b3ff`), but drive_time `c19c5296` was blessed-MINUS-the-nit — NOT the blob Lead QC'd. Lead's served-confirm diff caught the blob mismatch, re-diffed, confirmed behavior-identical, and re-blessed. Harmless this time, but it means "== blessed" was inaccurate and the reviewer had to catch it instead of being handed it.

**How to apply:** (1) After a bless, if I touch the file AT ALL, treat the result as un-QC'd until the reviewer re-blesses the new sha. (2) Hand the reviewer the delta proactively — name the old blessed sha, the new sha, and the exact 1-line change — don't make them discover it. (3) Never write "== blessed" for a blob the reviewer didn't literally QC; write "blessed <sha> + <this delta>, re-check?" A nit "drop whenever" is permission to make the edit, not a pre-bless of the edited blob. Pairs with [[feedback_staged_mirror_stale_base_refetch]] and [[feedback_push_compare_and_swap]] (sha discipline).
