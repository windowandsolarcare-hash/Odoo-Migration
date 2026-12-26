---
name: project_nextvisit_candidates_n_plus_1_batch
description: /owner/api/nextvisit/candidates N+1 Odoo reads caused a 10s-timeout dead-end; fixed by batching + the byte-identical-by-construction refactor technique
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-26T00:04:55.895Z
---

**Symptom (2026-12-25):** DJ tapped a row in the HUD "📅 Next visits to set" group; `v2_nextvisit.html` showed only "Next visit / Network hiccup loading the job — pull down and reopen" on good 5G. Two bugs: (1) the load genuinely failed; (2) "pull down" violates the pull-to-refresh ban and was a dead-end.

**Root cause (1):** the page's `jget('/owner/api/nextvisit/candidates?so_id='+SO, 10000)` has a 10s client `AbortController` cutoff. The endpoint (`routers/owner/new_job.py:api_nextvisit_candidates`) was **N+1 on Odoo**: `_nv_source_job` search_reads up to 40 past property jobs, then calls `_nv_service_lines` (a separate `sale.order.line` read) **per job** until a type matches — and runs **twice** (outside + inout). Worst case ≈ 80 sequential RPCs → under any Odoo latency/429 it exceeds 10s → the promise rejects → the `.catch`. NB: a server 500 does NOT hit this message — the endpoint is try/wrapped and returns JSON even on error, which routes to `.then` → "Could not load this job." The "network hiccup" wording specifically means the request was cut off/timed out.

**Fix:** batch to ~3–5 RPCs — ONE property-history search + ONE `sale.order.line` read over ALL candidate order_ids (`['order_id','in',[ids]]`), group by order_id in Python, classify each via the unchanged `_nv_line_type`. Plus HTML: a real "Tap to retry" button (re-invokes `boot()`, `booting` re-entrancy guard, `.finally` reset), timeout 10000→20000, and an abort-vs-error distinction. Shipped live 2026-12-25 (deploy 527c340a); RPCs 10→4 avg (up to 17→4). The row link was always a clean `?so=<int>` (`'/owner/nextvisit?so=%d'%int(new_so_id)`), NOT a wrapper — that hypothesis was wrong.

**★ REUSABLE TECHNIQUE — byte-identical-by-construction for money-adjacent perf refactors:** this preview drives which price lines DJ clones into the next visit, so output had to stay byte-identical. Key move: use the fast/batched data ONLY to SELECT the winner, then **rebuild the selected result (summary + total) via the UNCHANGED helper** (`_nv_service_lines`, which is `order:'sequence'`) — never from the batched/reordered data. A first cut that built the summary from the batched read re-sorted a sequence-tie (SO 8396's source SO had 3 lines all at sequence=10) and changed the summary string though the total matched. Classification is order-independent (`_nv_line_type` only reads product_id+name, sets flags), so batched classify is safe; only the *displayed* summary needs the original ordering. Verify with an **OLD-vs-NEW differential** (`nv_verify.py`: both impls embedded, full-dict `json.dumps(sort_keys)` compare, shared header to isolate the changed logic) across heavy-history + both-types + None cases. Accepted non-blocking bound: the batched line read uses a global `limit:4000` across ≤41 orders (vs per-order 200) — ~100× headroom, unreachable; summary/total are unaffected regardless (always rebuilt via the 200-cap helper).

Links: [[feedback_lazy_on_demand_not_prefetch]], [[feedback_odoo_verify_content_not_status]], [[feedback_nothing_fails_silently]], [[feedback_money_adjacent_staging_risk_calibrated]], [[feedback_disable_pull_to_refresh]].
