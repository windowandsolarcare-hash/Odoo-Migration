---
name: project_render_multiinstance_per_instance_cache
description: Render runs numInstances=2 → every module-level in-memory cache/signal is PER-INSTANCE; cross-instance invalidation must go through the shared store
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-04T16:05:56.847Z
---

The Render web service `srv-d78le0fkijhs738dsli0` runs **numInstances=2** (starter plan, verified via REST API `/v1/services/<sid>` → serviceDetails.numInstances). So **any module-level dict used as a cache or an invalidation signal is PER-INSTANCE** — a write on the instance that handled request A does NOT update the other instance's copy. The shared source of truth is Odoo `ir.config_parameter` (and PG when `SMS_DB_URL` is on); in-memory state is not shared.

**Why it matters (the bug class):** a cache that is invalidated purely by a per-instance in-memory signal will STALE-SERVE whenever the read lands on a different instance than the write. The load balancer routes freely, so this is routine, not rare.

**Confirmed instance (2026-12-04, Diane Rabin "Inbox thread stale"):** `sms.py` `inbox_thread`'s thread-open fast-path served a cached payload while a per-instance freshness signal (`_PARTNER_TS` / `_CONV_TS` module dicts) was unchanged. DJ's reply was written on instance A (bumped A's signal only); the next read hit instance B, whose signal never advanced → B served its PRE-reply cached payload as "provably unchanged" (carrying old messages AND old `needs_reply` status). The cache-less job "Texts" path (`thread_by_partner`) was always correct. Fix (commit 45b29ec8): source the freshness signal from the SHARED store — new helper `_shared_thread_sig(pid, norm)` reads a shared per-partner stamp `wsc.sms.pts.<pid>` (written in `_conv_set`'s existing advance-gate via `_pset`), else the opened norm's summary/conv `last_ts`. A '' sig matches '' (no write yet = serving cached is correct); any real write diverges → rebuild; a cross-instance regression can only OVER-bust (safe), never stale-serve.

**How to apply:** before trusting ANY in-memory cache/signal for correctness, ask "is the invalidation signal shared across instances?" If it lives in a module-level dict, it is NOT. Route the bust through the shared store (a param the write already touches, e.g. summary `last_ts`, or a dedicated `wsc.*` stamp key). TTL'd SWR caches self-heal (they recompute from the shared store on TTL) — the danger is caches gated ONLY on an in-memory signal with no TTL.

**Still per-instance (latent, NOT yet fixed — same class):** the inbox LIST's SWR bust counter `_INBOX_MUT` (self-heals via TTL, lower impact), and other process-global caches. Related: [[project_render_oom_memory_leak_502s]] (same dicts flagged as never-evicted memory-leak suspects — a DIFFERENT concern: memory, not coherency), [[project_502_healthcheck_hang_hud_feed_cascade]] (per-instance feed cold-build). See [[project_render_rest_api_fallback_when_mcp_down]] for how to read numInstances when Render MCP is down.
