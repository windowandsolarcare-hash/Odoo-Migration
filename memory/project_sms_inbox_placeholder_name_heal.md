---
name: project_sms_inbox_placeholder_name_heal
description: "SMS inbox thread showed a bare job/SO number (e.g. '265080') instead of the customer name (Gordon Bunch). Two-layer fix (LIVE 2026-11-30): (1) widen the re-resolve guards via _is_placeholder_name so a bare-digit name self-heals; (2) backfill_links also reconciles the wsc.inbox.sum.<norm> LIST projection against the blob — because the inbox LIST renders from that summary, NOT the conv blob, and the summary only recomputes on a MISS, so a repaired blob does NOT self-heal the displayed list."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-11-30T18:21:49.430Z
---

**The bug:** an SMS inbox thread (Gordon Bunch, phone 8183243749) displayed the name `265080` — a bare SO/job number that leaked in as the thread name at seed/ingest time, before the res.partner contact existed. The old re-resolve guards only healed an empty or `Unknown…` name, and the append-path heal was nested inside `if partner_id and not conv.get('partner_id'):` — so a thread that ALREADY had partner_id (Gordon did) could never re-run the heal.

**★ The non-obvious root (why fixing the blob wasn't enough):** a thread lives in TWO stores. The conv **blob** (`wsc.inbox.<norm>`) and a **list-summary projection** `wsc.inbox.sum.<norm>` (built by `_summary_from_conv(norm, conv)` in routers/owner/sms.py:415; prefix `INBOX_SUM_PREFIX` :413). **The inbox LIST renders from the summary, NOT the blob.** The summary is normally refreshed at the `_conv_set` chokepoint (~sms.py:470). Any code path that writes a blob DIRECTLY (bypassing that chokepoint — e.g. `backfill_links`) drifts the summary, and `_bulk_summaries`/`_summaries_for` only RECOMPUTE ON A MISS — a present-but-stale summary never self-heals. So Gordon's blob could read "Gordon Bunch" while the list still showed "265080".

**`_is_placeholder_name(nm)`** (new helper, sms.py): True iff name is empty/None, `startswith('Unknown')`, or `nm.isdigit()` (a bare job/SO number). A human-set name is never all-digits, so it's never clobbered; and heals only ever overwrite with a resolved real name (worst case = value-preserving no-op), never blank/corrupt.

**Fix — two commits, both LIVE 2026-11-30, Lead firsthand byte-QC:**
- **e35285fc** (blob heal): new `_is_placeholder_name`; append-path guard widened to `if name and _is_placeholder_name(_cur_nm)` and **dedented out of the partner_id branch** so an already-linked thread still heals on any event carrying a real name; backfill guard widened to `if not _is_placeholder_name(nm)`.
- **dc5ca05a** (summary reconcile): `api_inbox_backfill_links` now, for EVERY scanned thread, reconciles the list-summary against the blob — `s = _bulk_summaries(all_norms).get(norm); if (not s) or s.get('name') != conv.get('name'): _pset(INBOX_SUM_PREFIX+norm, _summary_from_conv(norm, conv))`. Bounded to genuine mismatch/absent; writes the canonical summary; 429 on the bulk read → `_bulk_summaries` serves last-good, worst case = correct-from-blob rewrites, never wrong data. New response field `summaries_reconciled`.

**Proof (firsthand, live params):** Gordon `wsc.inbox.sum.8183243749` name `'265080'` → `'Gordon Bunch'` (partner_id 27346). Operator re-run JSON `{"scanned":468,"linked":0,"summaries_reconciled":11}` — the reconcile healed **11** drifted threads, not just Gordon (broader latent drift from past chokepoint-bypassing writes). Post-run full-store audit: **0** remaining summary/blob name mismatches across all 468, no collateral.

**How to apply:** if a repaired inbox thread still displays a stale name in the LIST, the `wsc.inbox.sum.<norm>` projection has drifted — reconcile the summary, don't just re-fix the blob. **Any code path that writes a conv blob directly MUST also refresh that thread's summary** (`_summary_from_conv` → `_pset(INBOX_SUM_PREFIX+norm, …)`, the chokepoint pattern at ~sms.py:470), or the list goes stale. `backfill_links` now self-heals this on every run. Resolves the earlier latent "sms.py unconditional conv['name'] clobber" follow-up.

Related: [[project_shared_text_thread_component]], [[project_inbox_pg_reroute]], [[feedback_reuse_canonical_endpoint]] (reconcile reuses `_summary_from_conv`), [[feedback_audit_stamp_confirm_firsthand]].
