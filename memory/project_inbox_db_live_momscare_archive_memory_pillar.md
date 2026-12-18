---
name: project_inbox_db_live_momscare_archive_memory_pillar
description: "LIVE sms_conversations inbox store = momscare-db (sealed, empty allowlist, unreachable externally/by MCP); wsc-memory-pillar's copy is the pre-migration ARCHIVE frozen 2026-09-21."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-18T16:03:43.145Z
---

The inbox (`sms_conversations`, `sms_thread_cache`) table exists in BOTH Render Postgres instances, which is a trap:

- **wsc-memory-pillar** (`dpg-danl5vqjnfac7390g8g0-a`, allowlist `0.0.0.0/0` = reachable by `query_render_postgres` / externally) holds a copy — BUT it is the **pre-migration ARCHIVE, frozen at 2026-09-21** (max `last_ts`/`updated_at` = 2026-09-21T23:38Z, 257 rows). Querying it looks live but returns 3-month-stale data.
- **momscare-db** (`dpg-daocj0btqb8s73eq8kt0-a`, allowlist `[]` = EMPTY, 15GB) is the **LIVE store** that `SMS_DB_URL` points to now. The migration happened 2026-09-21 (`scripts/migrate_sms_to_pg.py`), FROM memory-pillar TO momscare.
- momscare-db blocks ALL external connections incl. the Render MCP (MCP offers to add 3 IPs to the allowlist — **do NOT**, per Lead 2026-12-18). The only read path to the LIVE inbox is the app itself (runs inside Render, uses the internal `SMS_DB_URL`) via an owner-authed endpoint (`/owner/api/inbox/list`, `/owner/api/inbox/thread`) or a blessed read-only diagnostic. Operator holds the owner session.

**Why:** verifying "does customer X have an inbox conversation?" against memory-pillar gives a false negative — X may have texted since Sep 21 and the live row lives in sealed momscare-db.

**How to apply:** to confirm a LIVE inbox conv, go through the app (Operator owner-session fetch), not `query_render_postgres`. memory-pillar is only good for "did this exist BEFORE the Sep-21 migration." The conv `data` JSONB keys are: name, norm, phone, partner_id, msgs, status, tags, priority, unread, last_ts, last_dir, snooze_until, draft, draft_vm — **NO street/address**, so an inbox search cannot match a customer's address from the store; address matching must resolve via `partner_id` → Odoo `res.partner.street`.

Related: [[project_schedule_picker_failed_to_load_swr]] (same per-instance/cache themes), [[feedback_data_location_odoo_vs_postgres]], [[feedback_odoo_verify_content_not_status]].
