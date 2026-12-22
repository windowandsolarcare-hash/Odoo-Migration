---
name: feedback_verify_config_premise_before_building
description: "When a line of work is GATED on a config/env/runtime STATE (a flag, an env var set, a store active), verify that state is actually true in the RUNNING system firsthand before building/QC/diagnosing a chain on it."
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-22T21:18:06.683Z
---

★ When a whole line of work is GATED on a config / env / runtime STATE — a flag like `pg_on()`, an env var being populated, a store being "active" — VERIFY that state is actually TRUE in the running process, FIRSTHAND (a probe endpoint / live read), BEFORE building, QC'ing, or diagnosing a chain of work on top of it. Do not assume the gate is satisfied.

**Why:** 2026-12-22 — a persist-on-open fix, a truncation guard, a direction/truncation backfill, AND a "split-brain migration" dry-run endpoint were all built/QC'd/diagnosed on the premise that the momscare SMS Postgres store was live (`pg_on()==True`). It was NOT: `SMS_DB_URL` was EMPTY in prod (a cutover prepared but never completed) → `pg_on()==False` on every instance, always → the app had been running on the LEGACY Odoo-param conv store the whole time → every pg-gated feature was INERT (dormant no-ops), and the alarming "active split-brain across instances" was a MISREAD of a disconnected, stale migration TARGET (momscare 257 convs < Odoo-param 493 — behind, not a live diverging copy). Hours of work + a customer-facing "messages are stranded/lost" alarm to DJ, all from the unverified premise. Operator's `store_probe` (reading `pg_on` + the env value IN-PROCESS) was the ground truth that finally caught it.

★ THE SPECIFIC TRAP: `SMS_DB_URL` appeared in Render `list_environment_variables`' KEY list, and that was taken as "it's set." **Key present ≠ value set.** The slot existed with an EMPTY value. A service's key-list proves the slot, never the value.

**How to apply:** before a config-gated build/diagnosis, confirm the gate's LIVE value via a probe/endpoint/firsthand in-process read (`store_probe`-style) — not the service's key list, not a prior assumption, not another session's inference. If no probe exists, add/ask for one FIRST. And never flip a store/gate to "fix" it without reconciling data both sides (flipping SMS_DB_URL→the 257-conv target would have vanished ~236 live convs). Ties [[feedback_verify_limits_before_declaring]], [[feedback_batch_send_verify_roster_not_just_text]], and the Ellen "verify against the authoritative record" lesson.
