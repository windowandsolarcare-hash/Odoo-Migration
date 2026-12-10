---
name: project_alternating_service_autoflip
description: "Alternating maintenance service (full inside+out <-> outside-only each visit). The TWO canonical window poles, the x_studio_x_alternating field quirks, and how the auto-flip works: it drives ONLY the single-frequency spawn (create_next_maintenance_so), cadence is disjoint. SHIPPED LIVE 2026-12-10."
metadata:
  node_type: memory
  type: project
  originSessionId: 0c13ca66-cba4-46fa-a848-bc5d46668894
  modified: 2026-12-10T21:07:22.419Z
---

**2026-12-10 — SHIPPED LIVE: "Alternating" maintenance auto-flip** (brain.py 80b7cedf + new_job.py e349644e; Lead byte-QC GREEN, deploy dep-dcdh5uaj2agc73cu767g live 21:03:42Z healthz 200; round-trip GREEN via Operator). DJ wanted TRUE auto-alternation: each maintenance visit flips full inside+out ⇄ outside-only, instead of DJ remembering to pick it.

**★ THE TWO CANONICAL WINDOW POLES (verify-don't-guess result):** `x_studio_x_studio_x_studio_job_type` (sale.order) is a **25-value selection**, NOT a clean binary. The real alternating pair — derived from the 36 alternating-flagged customers' 346 SOs (79% of their jobs; textbook Out→In&Out→Out sequences) — is exactly the pair **already hardcoded at `new_job.py` `_NV_LABEL`**:
- in/out pole = **`Windows Inside & Outside Plus Screens`**
- outside-only pole = **`Outside Windows and Screens`**
Reuse `_NV_LABEL` (and `_NV_OUTSIDE_PID=103` / in+out product `141`, used by `_classify_job` to classify a job's pole by LINE CONTENT). All other job types (Combination of Services, Solar Panel Cleaning, etc.) are NON-poles → the flip falls back to copy.

**★ `x_studio_x_alternating` is a free-text CHAR on res.partner (the PROPERTY record), not a selection.** Live values are messy: 'Yes'(28)/'TRUE'(2) yes-ish vs 'No'(280)/'FALSE'(190)/False. **Read it case-insensitively** — `(val or '').strip().lower() in ('yes','y','true','1')`. The new UI writes clean 'Yes'/'No' going forward.

**WIRE-UP (Part 1, brain.py):** the job-detail Property editor now has an editable **Yes/No select** (`cust_alternating`): added `x_studio_x_alternating` to the property read, the `_fld(...,'cust_alternating',True,'select',['Yes','No'])` row, and `'cust_alternating':'x_studio_x_alternating'` to `_CUST_PROP` (writes the PROPERTY). The shared panel renderer `_job_detail_panel.js:466-474` renders `type=='select'`+options and POSTs changed `data-key`s to `/owner/api/brain/job` (owner-cookie-walled).

**ENGINE (Part 2a, new_job.py `create_next_maintenance_so`):** before the job_type copy (~L755), read the property's alternating flag (best-effort, fail-closed to False) + build `_POLE_OPPOSITE` from `_NV_LABEL`; then set the spawned job_type to the **opposite pole ONLY when alternating is on AND the completed type is a known pole**, else byte-equivalent copy. The next-visit card is prefilled with the flipped pole (`_emit_nextvisit_card(new_id, prefill_type=...)`) so it SHOWS the resolved type — needed because the picker classifies by line CONTENT (`_classify_job`) and the spawn copies the OLD pole's lines. **No price invented:** the card's confirm replaces lines from a REAL prior job of that type (`api_nextvisit_candidates`), so line/price correction happens on DJ's reviewed tap, not in the spawn. Non-alternating customers = byte-identical behavior.

**★ Alternating drives ONLY the single-frequency path — cadence is DISJOINT by construction.** `create_next_maintenance_so` returns via `_create_cadence_next(...)` (opt-in `wsc.cadence.<pid>` config) BEFORE the flip code, so a cadence customer (e.g. Norm Woodel) never hits the flip. Cadence stays config-driven (`default_type` + `seasonal` via `_seasonal_prefill`). Lead DECLINED layering alternating onto cadence (they're alternative mechanisms: alternating = simple single-frequency customer; cadence = explicitly configured). Don't add an alternating-flip to the cadence path.

**Why:** DJ wanted the next maintenance visit to auto-pick the opposite window scope without him remembering, while keeping his review seat (the next-visit card shows + lets him override). **How to apply:** for alternation, the pole pair is `_NV_LABEL` (never guess job-type strings — it's a 25-value list); the flag is a free-text char read case-insensitively; keep the flip in the single-frequency spawn only. ORGANIC OBSERVE PENDING (report to Lead when it fires): the first real single-frequency Done-maintenance spawn for an alternating-flagged property (Alan Smith prop 27343 is armed) should produce the OPPOSITE pole + the card showing it. Related: [[feedback_no_guessing_on_fields]], [[feedback_reuse_canonical_endpoint]], [[feedback_cant_headlessly_seed_is_security_feature]], [[feedback_dj_operating_instincts]], [[project_new_job_via_app_endpoints]].
