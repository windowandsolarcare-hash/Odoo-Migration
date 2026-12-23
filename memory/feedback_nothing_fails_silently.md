---
name: feedback_nothing_fails_silently
description: "★ DJ 2026-12-22 — \"Nothing should ever fail silently.\" Every unattended job (email matcher, reminders, SMS queue, webhooks, Odoo auth) needs a health check plus an alert to DJ when it errors or goes quiet. Expiring credentials get a dated reminder ahead of time."
metadata:
  node_type: memory
  type: feedback
  originSessionId: 50c3f0f1-7139-4225-841d-cfe0e4699b31
  modified: 2026-12-22T16:21:15.599Z
---

The Zelle/Venmo email matcher lost Gmail access around 2026-12-09. Nothing alerted anyone, and four payments went unmatched (Ellen Fix, Greg Chevalier, Gayle Ormond, Gregg Whitney) until DJ noticed by hand. The same day, an inbox Send bailed with no message.

DJ: "Failing silently is the worst words I hate to hear... there should be an alert that pops up and says, look, this didn't happen... it can't be to have it fail."

**Why:** DJ can't know how Gmail passwords or tokens work. The fleet is expected to know, watch for it, and warn him.

**How to apply:** every unattended or background job records its last success, and a server-side watchdog alerts DJ (by text if it's money or customer-facing) when a job errors or goes quiet past its interval. Any credential with a renewal cadence gets a reminder well ahead of time. Every user-facing action shows success or failure on screen, never a no-op. Treat a silent failure as a release blocker. The watchdog build was routed to Lead on 2026-12-22. See [[feedback_durable_watcher_not_session_cron]].
