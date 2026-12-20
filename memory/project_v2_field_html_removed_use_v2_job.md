---
name: project_v2_field_html_removed_use_v2_job
description: "v2_field.html was REMOVED from the live server (404). The live job-open deep-link is /static/owner/v2_job.html?open_so=<id>. CLAUDE.md §10's \"v2_field.html is the live field screen\" is STALE and caused a real dead-link bug."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-20T18:43:24.674Z
---

**Verified 2026-12-20, firsthand (Lead gh api + Operator authed test):** `/static/owner/v2_field.html` does NOT exist on the live server — it returns FastAPI 404 `{"detail":"Not Found"}` (gh api contents → 404; Operator's signed-in fetch → 404). It was consolidated INTO `/static/owner/v2_job.html` (see the `v2_job.html:942` comment: "COPY of v2_field.html that opens a single job INSTANTLY via ?open_so").

**The live job-open deep-link is `/static/owner/v2_job.html?open_so=<SO_ID>`** — verified 200, 141,394 bytes, and used by ~17 live v2 pages (v2_inbox, v2_command, v2_customers, v2_myday, wsc_thread.js, …). Use THIS for any HUD card / link that opens a job. Never `v2_field.html`.

**CLAUDE.md §10 is STALE on this point.** It still says "v2_field.html (V1) DOES now have a live V2 twin — v2_field.html — and v2_field.html is the LIVE field screen … every v2 page deep-links to v2_field.html?open_so=". That is no longer true (the file was removed/consolidated into v2_job.html after that 2026-10-23 note). Flagged to DJ to correct §10 (v2_field → v2_job for the job-open link).

**Why it matters — real bug 2026-12-20:** Operator built two HUD job cards (Noel Emi, SO 265102, `operator:newjob-confirm:17878`; and Oscar, `operator:softtarget:17381`) using a `v2_field.html?open_so=` action href taken from CLAUDE.md §10 → tapping them opened `{"detail":"Not Found"}`. DJ reported "HUD - this is what i get." Fixed by repointing both cards to `v2_job.html?open_so=` (Operator, verified 200 signed-in).

**Scope checked firsthand (Lead):** NO live page links to v2_field.html — only `_archive_v1/v2_schedule.html` (not served) and two code comments. So the only dead links were those two stored operator cards, now fixed.

**How to apply:**
- Any card/link that opens a job → `/static/owner/v2_job.html?open_so=<id>`.
- A HUD card tap landing on `{"detail":"Not Found"}` = the card's action href points to a route/file that does not exist. The feed/card builder is NOT at fault: `feed.py` `api_feed_submit` stores the submitted card's href AS GIVEN (caller-supplied), so a dead link is card-DATA, fixed by recreating the card with a valid href — not a code fix. CODE-verify the destination route actually exists (gh api contents / ENDPOINT_MAP) before using it in a stored card.
- Owner-walled pages can't be served-confirmed by deploy-status + /healthz; an AUTHED read (Operator) is the real served-confirm. See [[feedback_verify_collection_and_live_pipe]].

Related: [[project_two_quote_pages_two_launchers]] [[project_field_deeplink_return_latch]] [[project_hud_live_list_blank_malformed_card]] [[project_feed_hud_pin_serve_time_float]]
