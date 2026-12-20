---
name: project_operator_action_card_recipe_match_state
description: "Operator's HAND-BUILT HUD action cards must have label + urgency + pin + destination that MATCH the job's real actionable state. Two 2026-12-20 DJ-confusion bugs came from mismatches. Lead design rule."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-20T20:08:44.431Z
---

**Context:** Operator hand-builds HUD action cards (no generator emits them) by POSTing `/owner/api/feed/submit` with a caller-supplied `item` (label, why_now, urgency, pinned, action.href). `feed.py` stores the item AS-GIVEN (`api_feed_submit` → `submit_item`), so card correctness is entirely the creator's responsibility — a bad card is DATA, not a builder bug.

**Two DJ-confusion bugs, 2026-12-20, both label/destination/state mismatches:**
1. `operator:softtarget:17381` (Oscar) — PINNED in the top "act now" lane for a target 5+ months out; `why_now` asserted a WRONG SO state (said "stays in Needs-Scheduling" but SO was `Next Appointment - Text` / past date_order); destination opened a STALE old job. (Resolved when DJ converted it to a real near-term booking — at which point pinned IS correct.)
2. `operator:newjob-confirm:17878` (Noel Emi, SO 265102) — labeled like "send the confirmation," but destination = `v2_job.html?open_so` (opens the JOB to set price), with price $0 TBD + ok-to-text FALSE → nothing was staged to send; DJ tapped and landed on a job "just sitting there." Contrast a proper confirm card (Bonnie) = `v2_inbox.html?open=<pid>&draft=...` pre-filled, review-first.

**DESIGN RULE (Lead-owned, applies to any session building action cards):** a card's label + urgency + pin + destination MUST match the job's REAL actionable state.
- **"Send confirmation / reply" card** → only exists once the job is READY in the BUSINESS sense (e.g. a price is set, if the message quotes one) and MUST carry the PRE-FILLED inbox draft. ⚠ CORRECTION 2026-12-20: readiness is NEVER gated on `ok_to_text` — that field is NOT a texting gate; the only no-text rule is the customer's explicit Do-Not-Contact. See [[feedback_never_gate_text_on_ok_to_text]]. The card still MUST carry the pre-filled inbox draft (`/static/owner/v2_inbox.html?open=<pid>&draft=...`), review-first: Approve opens the thread pre-filled and DJ sends. (See [[feedback_no_inventing_customer_lines_hud_confirm]].)
- **Job NOT ready (price TBD / ok-to-text false)** → a SETUP card labeled for what it needs ("Set price for X — <date>"), destination = the job (`v2_job.html?open_so=<id>`). Never label a setup step "confirm."
- **Pin only NEAR-TERM actionable cards** (single/immediate/drops-when-done); far-out reminders stay UNPINNED in the feed. ([[feedback_dan_requested_cards_top_pinned_lane]])
- **`why_now` must reflect VERIFIED SO state**, never an unverified claim; destination must be a live route ([[project_v2_field_html_removed_use_v2_job]]).

**How to apply:** these recipes live in Operator's hand-built card template (no generator → no code/Specialists fix). Nothing customer-facing is sent from a card without DJ's explicit okay (confirm/ack text is held review-first). Related: [[feedback_dj_operating_instincts]] [[feedback_hud_cards_live_not_inbox]] [[project_feed_hud_pin_serve_time_float]]
