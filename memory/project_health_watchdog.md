---
name: project_health_watchdog
description: "Server-side \"nothing fails silently\" watchdog — job_health heartbeats + web-push alerts (never Twilio), where it lives and how to enroll a job"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-22T19:50:18.551Z
---

Shipped LIVE 2026-12-22 (commit dabc8682; builder Specialists, Lead QC + spec HEALTH_WATCHDOG_SPEC.md). Catches any unattended/background job that fails SILENTLY — the lesson from the ~2-week paywatch freeze (a tick that "ran" but swallowed a post-fetch throw → unrecorded customer Zelles).

**What it is.** `routers/owner/health_watchdog.py`. Render Postgres (MEMORY_DB_URL) table `job_health` {job_name PK, last_success_ts, last_error, last_error_ts, interval_s, kind, alerted_state, alerted_ts}. ZERO Odoo. Same psycopg pattern as `specialist_paywatch._pw_pg`. Fail-OPEN everywhere (missing MEMORY_DB_URL / DB hiccup → inert, never blocks a real job or the app).

- `heartbeat(job_name, ok, error='', kind='internal', interval_s=900)` + thin `hb_ok`/`hb_err`. One line per job.
- `run_watchdog_tick()` — APScheduler cron `_scheduled_job_watchdog`, `minute='4-59/5'`. Reads job_health; a job is down if errored (last_error_ts>last_success_ts) or stale (now-last_success > interval_s × 3).
- `live_health_cards()` — feed_live LIVE_PRODUCER `_job_health_alerts`; a live HUD ops-card per down job (kind='attention', source='system'), auto-clears on recovery (dynamic id, NOT in LIVE_IDS).
- Endpoints (owner-walled): GET `/owner/api/health/status`, POST `/owner/api/health/run`, POST `/owner/api/health/selftest {action:'break'|'clear'}` (drives synthetic job `watchdog_selftest` for e2e).

**KEY DECISION — alerts are WEB-PUSH, never a Twilio text to DJ (DJ via Lead 2026-12-22).** DJ never wanted app texts to his own phone. ALL kinds (money/customer/internal) alert via the existing My Day push: `from .myday import _broadcast, _get_subs` → `_broadcast(_get_subs(), {title,body,url,tag})` (mirrors the 7am digest payload exactly; url deep-links `/static/owner/v2_hud.html`). The HEALTH_WATCHDOG_SPEC.md "TEXT DJ" lines are SUPERSEDED by web-push — build/read to this, not the stale doc wording.

**Overnight-defer:** a push raised during quiet hours holds and releases at 8 AM PT by reusing the SAME boundary as the customer-SMS hold-queue — `messaging.in_quiet_hours() and not messaging.quiet_paused()`. The */5 tick just doesn't broadcast while quiet AND doesn't mark alerted, so the first tick after 8am fires it. No new queue invented. The live HUD card still shows during quiet hours (silent/visual).

**ran-vs-succeeded is the core rule:** a job that RUNS but returns ok:false / fetched nothing / threw = ERR, not success. Throttle = ~1 push per job+state per PT-day (alerted_state/alerted_ts); recovery clears alerted_state and the HUD card drops on its own (no "recovered" ping — silent clear, Lead's call).

**To enroll a job:** instrument it in its `main.py` scheduler WRAPPER (`_scheduled_*`), not the job body — e.g. `_scheduled_paywatch` wraps the tick, inspects the result (ok:false/card_errors → hb_err), and calls `owner_health_watchdog.heartbeat(...)`. Currently enrolled: paywatch (money/900s), release_holds (customer/300s), reminders (customer/1800s). Add new unattended jobs the same way. Same rule for any future watchdog/alert: web-push via myday `_broadcast`, overnight-deferred, never Twilio.

**e2e VERIFIED firsthand 2026-12-22** (Operator drove the owner-walled selftest; Lead confirmed in Postgres): break → `watchdog_selftest` errored + `alerted_state='errored'` + push fired (11am, not quiet) + real jobs (release_holds, reminders) untouched; clear → `last_success_ts` newer than the error, `alerted_state` cleared, HUD card drops. The `job_health` PG lives on **wsc-memory-pillar** (`dpg-danl5vqjnfac7390g8g0-a`, ipAllowList `0.0.0.0/0` → directly queryable via Render MCP `query_render_postgres`).

**DEAD-MAN — LIVE + verified 2026-12-22** (health_watchdog.py commit 84d66f50 self-stamp; myday.py commit 9f72010f; deploy dep-dclcv09oa3dc73bu9bog): `run_watchdog_tick` self-stamps `heartbeat('health_watchdog', True, interval_s=300)` each run; `myday.deadman_check(subs, now_pt)` runs every `myday_notify_tick` (*/5, SEPARATE job) reading job_health for 'health_watchdog' via its OWN psycopg (not the watchdog module) → web-push "⚠ health watchdog looks down" if STALE (>interval×2.5) or the PG read THROWS (fail-LOUD), throttled ~1/PT-day IN-MEMORY (`_DEADMAN_LAST_ALERT` — survives a PG outage, resets on deploy = at most one extra), overnight-deferred; 7am digest carries "✓ watchdog healthy (last ran X)". ★ A MISSING row = "starting up" → returns '' / NO alert (Lead QC caught a day-one false-alarm: myday :2 fires before the watchdog's first self-stamp at :4 post-deploy; only a STALE existing row or a PG exception alerts). Verified firsthand: self-stamp row appears fresh at the first post-deploy :34 tick; the pre-:34 no-row window correctly stayed silent. Residual accepted: if myday._broadcast/VAPID push channel itself is down, nothing in-app alerts → off-box uptime monitor is the only cover (DJ deciding, not built).

**Credential-expiry reminders** (BOTH halves) — LIVE 2026-12-22 (health_watchdog.py commit 04d11d86 + main.py commit 4ac53a5f; deploy dep-dcld4ivik87s73bhoo70, 19:43 PT): hourly `_scheduled_cred_watch` (main.py, minute=23) → `health_watchdog.run_cred_checks()`. (A) registry `wsc.cred.registry` (Odoo ir.config_parameter), seeded REVIEW-ONLY (expires_on=None) for 8 known creds; sessions call `health_watchdog.cred_set(name, expires_on='YYYY-MM-DD', note)` to arm a countdown (DJ never touches Odoo); `_cred_review` pushes at the tightest of 14/7/1 days before expires_on, throttled 1/(cred,threshold) via `wsc.cred.alerted`, overnight-deferred. `_cred_registry` returns None on a read-failure → callers skip; `cred_set` ABORTS on a read-failure (never clobbers real dates with the seed — Lead QC caught both). (B) reactive `probe_odoo_auth` (trivial get_param; OdooBusy=transient→no flip, real auth error→hb_err) + `probe_gmail_auth` (IMAP login; imaplib.IMAP4.error→hb_err, network→no flip) hb into job_health → the watchdog */5 tick alerts a revoked key within ~5 min. Cost: hourly ~3 Odoo + 1 IMAP + 2 PG; idle 0. Verified no prior mechanism existed (`secret_sync.py` only rotates CHERYL_CLOUD_SECRET).

Related: [[project_paywatch_card_hud_only_delivery_gap]] (the HUD-only delivery gap — paywatch cards render only in v2_hud.html, not on v2_job.html; next build adds an additive job-screen surface, HUD card stays).
