# WSC App → Odoo: Call Budget & Architecture Proposal
*2026-12-20 · Lead · read-only audit, NOT a build · for DJ review*

## The problem in one line
The app makes **~2,150 Odoo calls every hour while NOBODY is using it** — ~97% from one background "prewarm" loop — and with Odoo answering **~2.6s per call** right now, that keeps Odoo's workers busy almost continuously, which is likely part of WHY every call is slow. We've optimized each screen in isolation ("20 calls is fine for this one") and never counted the total; it compounds.

## 1. Call budget (ranked, measured read-only)
**IDLE steady-state ≈ ~2,150 Odoo calls/hr** (nobody using the app), ~36/min, across 2 web instances:
1. **Prewarm feed builds — ~1,824/hr** — 2 full feed builds (~38 calls each) every 5 min × 2 instances, UNCONDITIONALLY. #1 by far. (main.py:886-887)
2. **Prewarm dashboard — ~264/hr** (main.py:893).
3. **Crons — ~60-90/hr** total (single worker; mostly armed-by-work/idle-cheap; reminders ~20-30/hr the largest).

**ACTIVE** (short DJ session; hot screens are SWR-cached so opens cost ~0 incremental, served from the prewarm-kept copy):
- Open a job detail: so_history 11 + brain/job 7 ≈ 18 each.
- **Customer search: 12 per call, UNCACHED, fires per keystroke** — worst user-driven source (dashboard.py:9614).
- Payroll week/stops: ~9 each (internal N+1 loops).
- HUD feed build ~37-40 — but SWR/prewarmed, so only on a cold/stale refresh.

**Per-call Odoo latency now ≈ 2.6s** (measured direct, bypassing the app = Odoo-side, ~10× normal 0.2s). A cold feed build ≈ ~18 serialized reads × ~2.6s ≈ the 20-29s DJ saw. The shipped HUD fix now serves the feed from the warm copy (~2.2s ≈ one Odoo call).

## 2. The professional architecture (proposal)
**Principle: read from our own fast copy; keep Odoo as the book of record.**
- **Daily-speed screens (HUD, texts/inbox, schedule, confirmations) read from a LOCAL copy in Render Postgres**, kept current by **background incremental sync from Odoo** (deltas, not full rebuilds). Reads become sub-10ms instead of 2.6s×N. Precedent: the inbox store already moved to Postgres (sms_store) — this extends that pattern. Matches DJ's own instinct (daily-speed screens on Render, background-synced to Odoo).
- **Money & record-of-truth stay in Odoo.** Invoices, payments, SO/job state = Odoo authoritative. Reads that must be exact (a payment decision) read Odoo directly; **all writes go to Odoo**, batched/queued, via the app's endpoints — never a raw write.
- **Batch everything.** Replace every N+1 loop (one read per item) with one bulk query (search_read / read_group many). The inbox already has a `_bulk_convs` helper for exactly this.
- **Hard per-screen Odoo-call budget.** A screen open costs at most N Odoo calls (proposed ≤3; 0 for a synced-copy screen). New work must meet it.

**Render vs Odoo split:**
- MOVE to a Render read-copy: HUD/feed cards, inbox/threads (done), schedule/day list, confirmations/reminders state, the customer+property directory for search.
- STAYS in Odoo (authoritative): invoices, payments, SO/job records, employees/payroll, and ALL writes.
- Sync: Odoo→Render deltas on a cadence + on mutation (the app already performs the mutations, so it enqueues a sync at the same time).

**Tradeoffs:** a synced copy can be a few seconds stale — fine for a HUD card, NOT for a money decision (those read Odoo). Sync is new code to build + monitor. Consistency rule: money is always Odoo-authoritative; the copy is for speed, never the source of a money decision.

## 3. Staged order (biggest hitters first)
- **Stage 1 — NOW, cheap, ~90% of idle load (the queued load-relief deploy):** make the prewarm freshness-aware / gate it off when an instance has served no traffic recently (+ widen cadence); dedupe the double blob reads; cache `/api/search`. → idle ~2,150/hr down to a few hundred.
- **Stage 2:** finish feed/HUD + inbox on the Postgres read model (extend sms_store) — feed cards built from Postgres, not ~38 Odoo calls.
- **Stage 3:** schedule + confirmations read models on Postgres + the incremental-sync service (Odoo→Postgres deltas).
- **Stage 4:** the uncached per-open readers (so_history, brain/job, payroll) → cache or read-model; batch their N+1s.

## 4. Standing rule (every builder, before shipping any screen)
> State the screen's **Odoo call count per open** and its **idle/background Odoo load**, and meet the per-screen call budget (**≤3 Odoo calls/open; 0 if served from the synced copy**). Count the **TOTAL fleet load** (× instances × cadence), never one request in isolation. Any new screen or change that adds background Odoo polling must justify it against the budget.

*Sources: static code audits + Operator's direct-XML-RPC latency measurement (~2.6s/call) + Render metrics (2026-12-20).*
