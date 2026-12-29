---
name: feedback_byteqc_must_fire_live_pipe_not_just_served_content
description: Byte-QC + green deploy + served-blob match is NOT enough for a behavior/endpoint change — exercise the REAL call before blessing
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-29T10:08:03.244Z
---

A code change can pass byte-QC (no-drift base, blob sha match, CR=0, py_compile/node --check, scoped diff), deploy green, and serve the exact blessed bytes — and STILL be broken at runtime. py_compile only catches syntax, not a wrong RPC/call SHAPE.

**Why:** 2026-12-29 the sched/states item-6 perf fix shipped a `search_read` with the domain passed directly as args (`['|',...,leaves]`) instead of wrapped (`[['|',...,leaves]]`). It compiled, deployed green, and the served blob matched blessed — but at runtime Odoo raised "search_read() got multiple values for argument 'fields'", the endpoint's `except: _rows=[]` swallowed it, and `/api/sched/states` returned ALL-EMPTY → Command Center showed every job "NOT SENT". I (Lead) had byte-QC'd it and verified deploy-live + served-content + clean boot, but NEVER exercised the endpoint's real behavior. Classic 200≠success. This is exactly what [[feedback_verify_collection_and_live_pipe]] + [[feedback_odoo_verify_content_not_status]] already warn about — the miss was not applying them to a `.py` change because "no static marker" made served-content feel sufficient.

**How to apply:** For ANY change on a data/endpoint path, the QC gate includes EXERCISING THE REAL BEHAVIOR, not just compile + served bytes:
- If the endpoint is curlable, fire the real LIVE request and check the response CONTENT (not status).
- If it's owner/auth-gated and can't be curled, REPRODUCE THE EXACT ODOO CALL (the new/changed search_read/read/write shape) against live Odoo read-only, both the old and new shape, and confirm rows/behavior — this is cheap (a ~10-line python with the key from the file) and it caught + validated this exact bug (old shape = error, wrapped shape = 501 rows).
- Watch for the swallow-trap: a broad `except: =[]`/`return {}` turns a runtime error into silent-empty, so a green deploy looks fine. Grep the changed block for bare excepts over the new call.
- Odoo `search_read` (and most model methods via `odoo_rpc`) take the domain WRAPPED: `odoo_rpc(model,'search_read',[[domain_leaves]],{'fields':[...]})`. A domain passed unwrapped as the args list misbinds positionally. Every existing call in the repo wraps it.

Served-blob == blessed proves the right code shipped; it does NOT prove the code works. Fire the pipe.
