---
name: feedback_dj_distrusts_hud_sends_texts_himself
description: "DJ 2026-12-20 — doesn't trust the HUD right now; sends customer confirmations/acks himself from the job screen; no new HUD customer-text cards; closed items are closed"
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-23T21:15:57.973Z
---

> **★ REVERSED 2026-12-23 (DJ via Dispatcher): DJ is GOING BACK TO USING THE HUD.** The "until the HUD is straightened out" condition below has been reached — the HUD send-state/trust work shipped (persistent Sending/Sent bubbles, 715eb01b, 2026-12-23). DJ now WANTS cards in the HUD again: specifically the Zelle "pick the right customer" routing cards must show in the HUD (top pinned lane) + the matched job screen (Zelle/Venmo section, auto-expanded Approve/pick button) + My Day. **The "no new HUD customer-text cards" freeze is LIFTED.** Building HUD cards DJ asks for is expected again. The one part below that STILL stands: items DJ marks done are CLOSED (don't re-report). The thread-link-with-draft method ([[feedback_dj_sends_from_screens_not_hud]]) also remains a good fast path; it coexists with HUD cards. Everything below is the superseded 2026-12-20 state, kept for history.

DJ standing change, effective 2026-12-20 (via Dispatcher), **until the HUD is straightened out**:

- **DJ does NOT trust the HUD right now.** He sends customer confirmations and acknowledgements **himself**, from the job's own **Send confirmation / Send acknowledgement** buttons and the thread screen — NOT from HUD cards.
- **No new HUD customer-text cards.** When a customer needs contacting, point DJ to the job's own buttons, not a HUD card. Do not build new features that create customer-text HUD cards.
- **Items DJ marks done are CLOSED.** Do not send further reports, corrections, or questions about a closed item. Only DJ's current OPEN items matter. (Example closed 2026-12-20: Bonnie + Rick Dec 28 confirmations — DJ sent them himself; the "did DJ tap?" sent-ledger question was settled, no send-path bug. Open item that day: Oscar's /appt missing Add-to-calendar.)

**Why:** DJ lost confidence in the HUD's customer-text card flow and wants direct, own-hands control of customer contact via the job/thread screens. Re-litigating or re-reporting items he's already closed wastes his attention (he's near his weekly token budget and field-busy).

**How to apply:**
- This is TEMPORARY ("until the HUD is straightened out") and is NOT a rip-out — existing `reminders_tick` HUD confirm cards stay (don't delete working code, rule 10). Just stop ADDING customer-text cards and stop pointing DJ at the HUD for sending.
- The send path is already tap-only (`messaging.send` only in DJ-tap endpoints) — so this is about UI emphasis + attention, not a code gate.
- When unsure if something is "closed," check whether DJ marked it done; if so, drop it silently — no report.
- Reorder fleet work to DJ's named open item first.
- A silent, zero-touch internal data-integrity fix (e.g. restoring real lost inbound texts to a thread) is OK even on a "closed" customer, because it supports DJ's own-texting workflow (he needs the thread accurate) — but do NOT report it to DJ.

Ties to [[feedback_hud_cards_live_not_inbox]], [[feedback_ok_to_text_is_not_a_gate]], [[feedback_acknowledgement_means_the_maint_headsup_flow]], [[feedback_escalate_to_dj_sparingly]], [[feedback_token_budget_fleet]].
