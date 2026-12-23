---
name: feedback_dj_sends_from_screens_not_hud
description: "DJ (2026-12-20): doesn't trust the HUD right now; he sends confirmations/texts himself from job + thread screens. No new HUD text cards. Items he marks done are closed — never raise them again."
metadata:
  node_type: memory
  type: feedback
  originSessionId: 50c3f0f1-7139-4225-841d-cfe0e4699b31
  modified: 2026-12-23T21:16:12.927Z
---

> **★ UPDATE 2026-12-23 (DJ via Dispatcher): DJ is GOING BACK TO USING THE HUD.** He explicitly wants the Zelle "pick the right customer" routing cards in the HUD (top pinned lane) + the matched job screen + My Day. The "no new HUD text cards" freeze is LIFTED — build HUD cards DJ asks for. The direct-thread-link-with-draft method below REMAINS a good fast path (not retired); it now coexists with HUD cards rather than replacing them. STILL stands: items DJ marks done are closed. See [[feedback_dj_distrusts_hud_sends_texts_himself]] for the fuller reversal note.

DJ (2026-12-20): "I'm done with the huds. Until we straighten that out someday... I am taking the confirmations myself. I'm running it through the screens myself because I don't trust the Hud anymore." Supersedes the earlier "customer texts ALWAYS via my HUD" until he says the HUD is trusted again.

**Why:** HUD cards failed repeatedly (blank feed, dead card links, frozen snapshot, cards missing or duplicated). He lost trust and now uses the job screen's own Send confirmation / Send acknowledgement buttons.

**PREFERRED METHOD (DJ 2026-12-20, "that worked really well... let's use this in the future"):** for any customer text, give DJ a DIRECT THREAD LINK with the text pre-filled: `https://wsc-field-assistant.onrender.com/static/owner/v2_inbox.html?open=<PARTNER id (customer), not a conversation id; Lead-verified 2026-12-20>&draft=<url-encoded text>`. It opens the customer's thread with the draft in the box; DJ reads it, edits if needed, and taps Send himself. Much faster than the HUD. Text = DJ's own words or the app's approved template (never invent lines); the link sends nothing.

**EVERY TIME (DJ 2026-12-20): whenever I say something is "ready to send", the reply must CONTAIN the tappable link itself, and repeat it in later replies while it is unsent. Never say "ready" without the link.**

**How to apply:** Don't build new HUD text cards for customers; point DJ to the job/thread screen buttons. Never send a customer text yourself. When DJ says an item is done (e.g. "they were done"), it is CLOSED: do not report, correct or ask about it again, and don't say the customer's name. Work one open person at a time. See [[feedback_dj_approve_once_then_execute]].
