---
name: project_inbox_db_live_momscare_archive_memory_pillar
description: "LIVE sms_conversations inbox store = momscare-db (sealed, empty allowlist, unreachable externally/by MCP); wsc-memory-pillar's copy is the pre-migration ARCHIVE frozen 2026-09-21."
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-20T23:21:45.114Z
---

★★ CORRECTION (2026-12-20, proven firsthand via a store-probe endpoint) — THIS MEMORY'S PREMISE IS WRONG. The LIVE inbox store is NOT PG/momscare-db. `sms_store.pg_on()` is **False app-wide** because `SMS_DB_URL` is set-but-EMPTY (key present, blank value), so the app reads/writes the **Odoo `ir.config_parameter` store** (`wsc.sms.conv.<norm>`) as the live store. The PG instances are a STAGED-BUT-NEVER-FLIPPED cutover: `SMS_DB_URL_MIGRATE` connects (momscare-db, ~257 convs seeded) but `SMS_DB_URL` was never populated, so PG never went live (momscare + wsc-memory-pillar are both migrate/archive targets, NOT the live store). To read the live inbox: query the Odoo config-param `wsc.sms.conv.<norm>` (odoo_rpc get_param) — reachable; do NOT chase momscare-db. Completing OR formally retiring the PG cutover is the Stage-2 SMS-store cure.

★ Related incident (2026-12-20): a VIEW endpoint `inbox_thread_by_partner` (sms.py) RE-SEED-CLOBBERED convs — on a transient-empty read (`_merge_partner_thread` None + `_conv_get` falsy) it treated a live customer as "never texted", rebuilt from `_conv_new_backfilled` (imported-history-only), and `_conv_set`-overwrote the live conv (Bonnie 4065398650 lost her Dec inbounds). GUARD shipped (commit 945cfb6b): never persist a re-seeded conv from a view (conv_set only for an EXISTING conv). Recovery tooling added (all owner/CRON_SECRET-gated, read-only except recover_append): `/owner/api/inbox/store_probe` (H1-vs-H2 fork, secret-free bools/counts), `/owner/api/inbox/reverted_scan` (PG-vs-frozen-param, moot now pg_on=False), `/owner/api/inbox/twilio_diff` (PARKED build), `/owner/api/inbox/recover_append` (append-only + idempotent + dry-run, content caller-supplied — used to restore Bonnie). See [[project_two_odoo_rpc_modules_and_hud_serve_path]].

(The below was written 2026-12-18 BEFORE the store-probe; keep for history but it mislabels PG as live — trust the correction above.)

The inbox (`sms_conversations`, `sms_thread_cache`) table exists in BOTH Render Postgres instances, which is a trap:

- **wsc-memory-pillar** (`dpg-danl5vqjnfac7390g8g0-a`, allowlist `0.0.0.0/0` = reachable by `query_render_postgres` / externally) holds a copy — BUT it is the **pre-migration ARCHIVE, frozen at 2026-09-21** (max `last_ts`/`updated_at` = 2026-09-21T23:38Z, 257 rows). Querying it looks live but returns 3-month-stale data.
- **momscare-db** (`dpg-daocj0btqb8s73eq8kt0-a`, allowlist `[]` = EMPTY, 15GB) is the **LIVE store** that `SMS_DB_URL` points to now. The migration happened 2026-09-21 (`scripts/migrate_sms_to_pg.py`), FROM memory-pillar TO momscare.
- momscare-db blocks ALL external connections incl. the Render MCP (MCP offers to add 3 IPs to the allowlist — **do NOT**, per Lead 2026-12-18). The only read path to the LIVE inbox is the app itself (runs inside Render, uses the internal `SMS_DB_URL`) via an owner-authed endpoint (`/owner/api/inbox/list`, `/owner/api/inbox/thread`) or a blessed read-only diagnostic. Operator holds the owner session.

**Why:** verifying "does customer X have an inbox conversation?" against memory-pillar gives a false negative — X may have texted since Sep 21 and the live row lives in sealed momscare-db.

**How to apply:** to confirm a LIVE inbox conv, go through the app (Operator owner-session fetch), not `query_render_postgres`. memory-pillar is only good for "did this exist BEFORE the Sep-21 migration." The conv `data` JSONB keys are: name, norm, phone, partner_id, msgs, status, tags, priority, unread, last_ts, last_dir, snooze_until, draft, draft_vm — **NO street/address**, so an inbox search cannot match a customer's address from the store; address matching must resolve via `partner_id` → Odoo `res.partner.street`.

Related: [[project_schedule_picker_failed_to_load_swr]] (same per-instance/cache themes), [[feedback_data_location_odoo_vs_postgres]], [[feedback_odoo_verify_content_not_status]].
