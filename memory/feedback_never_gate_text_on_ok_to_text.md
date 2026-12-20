---
name: feedback_never_gate_text_on_ok_to_text
description: "The \"ok-to-text\" / ok_to_text field is NOT a texting-permission gate. Never flag it, warn on it, or hold/delay/condition a customer text or card on it. The ONLY no-text rule is the customer's explicit Do-Not-Contact."
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-20T20:01:37.420Z
---

**DJ, 2026-12-20 (emphatic — he was upset a session raised it):** the `ok_to_text` field (a legacy Workiz-era field carried on jobs) is **NOT** a texting-permission gate. No session may flag it, warn on it, surface "ok-to-text is false," or hold / delay / condition a customer text OR a confirmation card on it.

**Why:** gating on `ok_to_text` produced a false "can't send / not ready" warning on Noel Emi's job (2026-12-20) that confused and upset DJ. The field's name misleads a fresh session into treating it as consent; it is not.

**The ONLY rule for not texting a customer is an explicit DO-NOT-CONTACT** — the customer said don't contact them: `res.partner.x_studio_x_studio_activelead == 'Do Not Contact'` (the "Active/Lead" field in CLAUDE.md's field table). Honor that and nothing else gates a text.

**How to apply:** build and send confirmation/reply cards and texts WITHOUT checking `ok_to_text`. A "confirm" card's readiness is only the business condition that matters to the message (e.g. a price if the message quotes one) + review-first; NEVER `ok_to_text`. 

**This CORRECTS my own [[project_operator_action_card_recipe_match_state]]**, which wrongly listed "ok-to-text true" as a confirm-card readiness gate (corrected). Do-not-contact honoring ties to [[feedback_no_inventing_customer_lines_hud_confirm]] (customer-facing sends stay review-first, DJ sends).
