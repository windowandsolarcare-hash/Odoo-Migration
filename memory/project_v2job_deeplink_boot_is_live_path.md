---
name: project_v2job_deeplink_boot_is_live_path
description: v2_job.html deep-link handler is boot() (NOT _applyFieldData); it opens the job + strips open_so first — put rs_date/planner logic in boot
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-28T22:41:32.699Z
---

**v2_job.html has TWO deep-link code paths, and `boot()` (~line 1949) is the LIVE one — `_applyFieldData`'s `?open_so` block (~1205-1222) is effectively DEAD.** On every load `boot()` runs first: if `open_so` and `window._openSoDone!==so0`, it sets `_openSoDone=so0`, opens the job via `openJobById(so0,...).finally(loadField)`, and SYNCHRONOUSLY STRIPS `open_so`/`date_raw`/`rs_*` from the URL via `history.replaceState` (same tick, before the `.finally` loadField runs). So by the time `_applyFieldData` reads `new URLSearchParams(location.search)`, `open_so` is gone AND `_openSoDone` is already set → its block never fires.

**Consequence (DJ live bug 2026-12-28):** the customer day-request deep link (`v2_job.html?open_so=<id>&rs_date=<d>&rs_win=<win>`, built identically by the New-booking tile row AND the HUD "📅 Set the time" card via `feed_live._sched_req`) opened the job but the planner NEVER opened — because the rs-handling lived in the DEAD `_applyFieldData` block and `boot()` never handled `rs_date`. It was deterministic, not a race (my first "timing race" diagnosis was WRONG; Specialists + Audit corrected it — verify which path is live before diagnosing).

**Fix (LIVE 2026-12-28, deploy a19e7f08):** moved rs-handling INTO `boot()` — capture `rs_date`/`rs_win`/`rs` BEFORE the strip, then chain the planner open off `openJobById(...).then(() => openJobRsModal(so0, customer, rsDate, win→13:00/09:00))` (rs=1/reserve=1 → plain planner). `openJobById` is `async`, resolves with `activeJob` set in both the schedule-hit and so_history paths, and NEVER rejects (swallows to an err panel) → `.then` always runs; `loadField` stays in `.finally`. Added `rs_date/rs_win/rs/reserve` to boot's URL-strip list. The dead `_applyFieldData` rs-branch left in place (can't double-open — boot strips `open_so` first). `openJobRsModal(soid,name,preDate,preTime)` is in `_job_detail_panel.js` and honors preDate (pre-selects the day; "customer-requested day wins over the SO's current date").

**Also shipped same package:** a **Postponed** job header showed its stale `date_order` (dead Dec 30). Now `_apHeaderWhen(job)` returns "Postponed — needs a time" for `status=='postponed'` (exact), and the panel IIFE (`_job_detail_panel.js`) blanks the "Scheduled/Was-due" label for postponed so they don't contradict. Scoped to postponed ONLY (submitted carries a legit requested day; canceled isn't "needs a time"). field.html has its OWN independent `_apHeaderWhen` (serves techs at /tech/field) — untouched. RULE: for any v2_job deep-link behavior, edit `boot()`, and confirm which handler is live before assuming. See [[project_field_deeplink_return_latch]], [[project_newbooking_tile_counts_sched_requests]].
