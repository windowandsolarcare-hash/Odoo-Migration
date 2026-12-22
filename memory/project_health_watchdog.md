---
name: project_health_watchdog
description: "Server-side \"nothing fails silently\" watchdog — job_health heartbeats + web-push alerts (never Twilio), where it lives and how to enroll a job"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-22T18:55:31.630Z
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

Related: [[project_paywatch_card_hud_only_delivery_gap]] (the HUD-only delivery gap — paywatch cards render only in v2_hud.html, not on v2_job.html; next build adds an additive job-screen surface, HUD card stays).
