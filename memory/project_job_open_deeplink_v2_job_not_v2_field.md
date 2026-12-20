---
name: project_job_open_deeplink_v2_job_not_v2_field
description: "Job-open deep link is /static/owner/v2_job.html?open_so=<id>, NOT v2_field.html (which 404s on the server)"
metadata:
  node_type: memory
  type: project
  originSessionId: c4c6184d-7f8f-4870-868c-f108044fcc77
  modified: 2026-12-20T18:40:40.406Z
---

The job-detail deep link that WORKS on the live server is **`/static/owner/v2_job.html?open_so=<so_id>`** (HTTP 200, ~141 KB). **`/static/owner/v2_field.html` does NOT exist on the deployed server — it returns 404 `{"detail":"Not Found"}`.**

**Why:** On 2026-12-20 DJ tapped a review-first HUD card I'd built for a new job (Noel Emi, SO 265102 / id 17878) whose action href was `/static/owner/v2_field.html?open_so=17878`. It showed only `{"detail":"Not Found"}` — a dead link. Root cause: wrong filename. CLAUDE.md §10's note that "v2_field.html is the live field screen / v2 pages deep-link to v2_field.html?open_so=" is **stale vs the deployed server** — every live v2 page actually links to `v2_job.html?open_so=` (v2_command, v2_activities, v2_analytics, v2_callcard, v2_maint_advance, v2_waiting, etc.). The tech field screen that does exist is V1 `/static/owner/field.html` (served to techs at /tech/field), not a v2_field static file.

**How to apply:** For any operator HUD card / link that opens a JOB, use `href = /static/owner/v2_job.html?open_so=<so_id>`. Never `v2_field.html`. To open a customer MESSAGE THREAD instead, use `/static/owner/v2_inbox.html?open=<partner_id>` (that one exists, HTTP 200). I had the same bad v2_field href on Oscar's soft-target card (open_so=17381) too — fixed both to v2_job.html, re-pinned, verified 200. Always probe a card's action href signed-in (expect 200 + real page bytes, not a 404 JSON) before calling the card done. Ties to [[feedback_odoo_verify_content_not_status]] and [[feedback_dan_requested_cards_top_pinned_lane]].
