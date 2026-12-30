---
name: project_notify_secret_gate_header_only
description: "Internal NOTIFY_SECRET-gated endpoints must auth HEADER-ONLY (x-notify-secret) + hmac.compare_digest, never ?secret= query, never =="
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-30T02:27:28.417Z
---

Every server-to-server / headless endpoint guarded by **NOTIFY_SECRET** must read the secret from the
**`x-notify-secret` HEADER ONLY** and compare with **`hmac.compare_digest`** — never from a `?secret=` query
param, and never with a plain `==`.

**Why:** a secret in a URL query lands in Render access logs + any proxy logs (exposure); `==` is a
timing-side-channel. Dispatcher/Lead caught this 2026-12-29; the old gates accepted
`request.headers.get('x-notify-secret','') or request.query_params.get('secret','')` + `== secret`.

**Canonical form (fail-closed-on-unset checked FIRST so compare_digest never runs against ''):**
```python
secret = os.environ.get('NOTIFY_SECRET', '')
if not secret:
    return False                       # fail-closed (fleet.py/notify.py keep their deliberate fail-OPEN `if secret:` wrapper)
got = request.headers.get('x-notify-secret', '')
return hmac.compare_digest(got, secret)
```

**How to apply:** when building ANY new NOTIFY_SECRET endpoint, use the header-only + compare_digest form from
the start. The central gate is `routers/owner/memory_store.py::_hook_auth_ok` (ship-system / maint_regen /
usage / context all call it — fixing it hardens that whole surface). Other inline gates hardened the same day:
`fleet.py` (/fleet/register), `notify.py` (/api/notify_dj), the 3 D-selftests
(gps_ping_store/hold_queue_store/confirm_state_store `_auth_ok`), and `debug_mem.py`. Token-sig handlers
(booking/calfeed/voicenote/hiring) already used `hmac.compare_digest` — leave them.

**Caller convention (verified 2026-12-29):** ALL callers already send the HEADER (fleet-register curl
`-H "X-Notify-Secret"`, usage-log, ship-bridge `headers={'X-Notify-Secret':…}`, the mem_* hook scripts,
boot-pack self-register). ZERO callers use `?secret=` — so header-only breaks nothing. If you ever ADD a
caller, send the header read from `C:/Users/dj/_notify_secret.txt` (never inline the secret). See
[[feedback_api_keys_via_file]] and [[feedback_never_relay_credential_via_session]].
