---
name: feedback_prefilled_thread_link_customer_texts
description: DJ 2026-12-20 — deliver any free-form/re-engage customer text as a pre-filled v2_inbox thread link DJ edits+sends himself (NOT a HUD card); exact format + the partner-id precision
metadata:
  node_type: memory
  type: feedback
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-20T23:39:44.496Z
---

DJ standing preference, 2026-12-20 (via Dispatcher): for ANY free-form or re-engage customer text, give DJ a **direct thread link with the draft pre-filled** — he reads it, edits, taps Send himself. He said it's much faster than the HUD and wants it used going forward whenever he says he wants to communicate with someone. Deliver such texts as this LINK in the reply, NOT a HUD card.

**Exact working mechanism (verified firsthand in static/owner/v2_inbox.html, 2026-12-20):**
`/static/owner/v2_inbox.html?open=<PARTNER id>&draft=<url-encoded text>`
- Boot parser (~line 1069-1086) reads `?open` + `?draft`; `if(_open) openByPartner(_open,_draft)`.
- `openByPartner(pid, draft)` (line 552-556) → `/owner/api/inbox/thread_by_partner?partner_id=<pid>` seeds/opens the conv → sets the reply box value to `draft` + focuses it. DJ reviews/edits/sends.

**CRITICAL precision — `?open=` is a res.partner PARTNER id, NOT a conv id or norm.** DJ's phrasing "conv id" is loose; pass the customer's `partner_id`. If you pass a conversation/norm id it's treated as a partner_id → thread_by_partner finds no partner → "No phone number on file" alert (broken). The draft pre-fill ONLY works via `?open=<partner_id>` — the `?c=<norm>` deep link opens the thread but does NOT pre-fill the draft (openThread takes no draft arg). URL-encode the draft text.

**Scope:** free-form + re-engage texts ONLY. Acknowledgements + confirmations still use their REAL flows (the job-screen Send confirmation / Send acknowledgement buttons), not this link.

**Text = DJ's own words or an approved template, NEVER invented.** (Same bar as [[feedback_no_inventing_customer_lines_hud_confirm]].)

**Why:** DJ distrusts the HUD right now ([[feedback_dj_distrusts_hud_sends_texts_himself]]) and finds the pre-filled link much faster; he keeps control (edits + sends himself). Same prefill-don't-act pattern as [[feedback_call_opens_dialer_never_dials]].

**How to apply:** Operator (and any session asked to "text <customer>") delivers the text as this link in its reply. Goes in the Operator boot pack.
