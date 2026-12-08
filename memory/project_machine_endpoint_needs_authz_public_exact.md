---
name: project_machine_endpoint_needs_authz_public_exact
description: "A NEW cookieless/machine endpoint under an owner-walled prefix (/printing, /owner, /cheryl) is 401'd by authz._authz_gate BEFORE the handler runs — add its EXACT path to authz.PUBLIC_EXACT and self-auth in-handler with its own token; only a BEHAVIOR verify (unauth → your 403, not the gate's 401) catches it"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-08T05:18:45.582Z
---

The app's owner-auth gate (`routers/authz.py` → `_authz_gate` middleware in `main.py` ~L1000, now **ENFORCING**, `AUTH_ENFORCE=1`) wraps the whole `/printing`, `/owner`, `/cheryl` prefixes. For a request with no valid owner/role session it returns **401 `{"ok":false,"error":"auth required"}`** (or an HTML redirect) and `call_next` never runs — so a NEW endpoint's own in-handler auth check NEVER EXECUTES.

**So any endpoint meant for a cookieless MACHINE caller (a curl / Mac script / agent sending its own token, not an owner cookie) must be added to `authz.PUBLIC_EXACT`** — a `frozenset` matched by exact `path in PUBLIC_EXACT` (NOT prefix), so only that one path is carved out (no sibling exposure). Then the endpoint self-authenticates IN-HANDLER with its own dedicated env token, **fail-closed** (unset/empty env → reject; constant-time `hmac.compare_digest`). The token replaces the cookie — correct for a machine POST, NOT a weakening. PUBLIC_EXACT membership also provides the R1 deny-by-default coverage (per the in-file line-~140 comment).

**Precedent entries in PUBLIC_EXACT:** `/printing/api/drive/download` (own `DRIVE_DOWNLOAD_TOKEN`), `/printing/api/nbhof/print-file` (own `NBHOF_UPLOAD_TOKEN`, added 2026-12-07), several `/owner/api/*` guarded by `NOTIFY_SECRET` (ship cards, telemetry/rate, stripe/reconcile_intent). Also `/printing/track/open` (open pixel, no token — truly public by necessity).

**Why this bites + how to apply:** a green Render deploy + `py_compile` pass + a byte-QC of the handler file ALL MISS this — the gate lives in a different file (`authz.py`) in front of the handler. 2026-12-07 NBHOF press-file: the 3 handler files were built, byte-QC'd (Lead), deployed — and the unauthed POST returned the gate's **401**, not the handler's 403, i.e. the Mac could never reach it. Caught ONLY by the served-confirm BEHAVIOR test (`feedback_verify_collection_and_live_pipe`). **How to apply:** (1) building a machine endpoint under an owner-walled prefix → add its exact path to `authz.PUBLIC_EXACT` in the SAME change and self-auth in-handler fail-closed; (2) ALWAYS behavior-verify after deploy — fire the real unauthed request and confirm it hits YOUR handler's reject (e.g. 403), NOT the gate's 401; a 401 means still gate-walled. Token value set by DJ/Operator in Render env (+ the machine's token file), never inlined or relayed ([[feedback_never_relay_credential_via_session]]). Related: [[feedback_owner_triggered_endpoint_uses_owner_cookie_not_token]] (owner/DJ-triggered endpoints use the COOKIE; this is the opposite case — a true machine caller), [[feedback_odoo_verify_content_not_status]].
