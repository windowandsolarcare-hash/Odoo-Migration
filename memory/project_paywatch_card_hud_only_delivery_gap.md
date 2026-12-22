---
name: project_paywatch_card_hud_only_delivery_gap
description: "The paywatch \"paid — Approve\" money card renders ONLY in v2_hud.html; it is absent from the job + thread screens DJ actually works from, so a payment can land and never reach him."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-22T18:43:20.255Z
---

**Verified firsthand 2026-12-22 (code read).** The paywatch payment-approval card (`id='paywatch:<so_id>'`, `source='billing'`, kind `approval`, created by `_submit_card` in `routers/owner/specialist_paywatch.py` → `feed.submit_item`) is rendered on **exactly one** screen: `static/owner/v2_hud.html` (the central HUD). `grep paywatch static/owner` returns only that file.

- The **customer thread** screen `v2_inbox.html` does NOT render it (only the `v2_needsyou_banner.js` / dj_alerts banner).
- The **job** screen `v2_job.html` does NOT render it either — it has its own separate manual **💵 Record Payment** section (`#payment-section` / `doPayment()`), unrelated to the paywatch card.
- A payment landing raises **no dj_alert banner and no web-push** — paywatch never calls `notify.push_dj` and never calls the myday web-push. The card just drops silently into the HUD feed.

**Why it matters (Ellen Fix 27352, the case that exposed it):** Zelle email 11:55 AM PT → card created 12:06 PM PT → it sat present for ~2h38m → DJ still verified by hand (his "Funds received, thank you!" text at 2:44 PM). The earlier "tick-lag gap" theory (DJ looked in the ~11-min window before the card existed) was **DISPROVEN by the timestamps**. Real cause: the card is **HUD-only**, DJ **doesn't watch the HUD** ([[feedback_dj_distrusts_hud_sends_texts_himself]]) and handles customers from their **thread + job** screens — so money-awareness lives off his working path, with nothing pinging him to it.

**How to apply:** to make a landed payment actually reach DJ, surface the paid status **where he works** — on the job/thread screen (e.g. the job screen shows "Ellen paid $125 via Zelle — Approve" when he opens it) — and/or a **phone web-push** (the app already has one: `myday._broadcast(_get_subs(), payload)`, the morning-digest channel; VAPID/pywebpush). Do NOT rely on the HUD feed alone for anything money/customer-critical ([[feedback_hud_cards_live_not_inbox]]). As of 2026-12-22 the payment→push piece is PAUSED pending DJ's explicit decision between push vs on-screen surfacing (he reversed an earlier plan to Twilio-text himself — he never wanted app texts to himself).

**Process lesson:** a "did/why it happen" question is settled against **authoritative records** (payment + card + text timestamps; which file actually renders the card), never inferred from secondary signals. This investigation reversed twice on inference before the records closed it. Ties [[feedback_lead_verify_causation_before_relaying_to_dj]] and [[feedback_ask_dj_first_when_data_differs]].

---

**ALSO verified 2026-12-22 — paywatch is ARMED-BY-WORK, not always-on polling (and how it goes "hot"):** the APScheduler job (`main.py` `_scheduled_paywatch`, cron `minute='6-59/15'`) wakes every 15 min, but `run_paywatch_tick()` (specialist_paywatch.py) does `aw=_awaiting(); if not aw: return` **before any Gmail connection** — so an empty awaiting list = no Gmail touch. A payment-request SEND arms a watch (`ir.config_parameter wsc.billing.awaiting.<so_id>`); approving/recording that payment disarms it. This is DJ's original design and it is STILL the live code (never replaced with round-the-clock polling).

- **Load:** while armed ~100 Gmail IMAP logins + ~500 Odoo calls/day; while nothing armed, 0 Gmail + ~240 light Odoo calls/day (every tick still runs `_reconcile_paywatch_cards()` + the awaiting check, Odoo-only).
- **The "it's draining the system" trap:** a watch that never disarms keeps Gmail polling forever. On 2026-12-22 `armed=3` every tick — Ellen Fix 17862 ($125, armed Dec 21, card unapproved so never disarmed), Eliza Prall 17775 ($350, armed Nov 14), Jose Merelies 17288 ($250, armed **2026-07-27 = paywatch launch day** → stale leftover). So elevated Gmail load = un-cleared watches, NOT a design regression. Clearing stale ones + approving the real one quiets it.
- **How to apply / optional hardening (DJ's call):** auto-disarm an awaiting entry when its SO goes paid/Done or after N days, so a watch can't hang armed indefinitely. To read the armed set: Odoo `ir.config_parameter search_read key =like 'wsc.billing.awaiting.%'`, non-empty `value` = armed.
