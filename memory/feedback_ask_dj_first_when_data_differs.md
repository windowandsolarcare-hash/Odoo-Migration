---
name: feedback_ask_dj_first_when_data_differs
description: "DJ (2026-12-20): when data differs from what we last knew (changed time/price/status), ask DJ \"is that accurate?\" FIRST; only chase agents if he says no. Most often he made the change."
metadata:
  node_type: memory
  type: feedback
  originSessionId: 50c3f0f1-7139-4225-841d-cfe0e4699b31
  modified: 2026-12-20T23:30:19.277Z
---

DJ (2026-12-20), after Oscar Arredondo's job showed 8:00 AM instead of the 10:00 AM we booked and I sent two sessions to trace who changed it: "Most times that is accurate. I made the change. You don't need to go sending a bunch of agents... Just ask me, is that accurate or not? If I say no, then chase the agents... just because the last thing you knew doesn't mean that's the last thing I did."

**Why:** DJ edits jobs directly in the app all day; our last-known state goes stale. Tracing wastes agent time and his attention.

**How to apply:** If a record differs from what we last knew, ask DJ one short question ("Oscar shows 8:00, was that you?") before routing any investigation. Investigate only if he says it's wrong. Exception: errors, failures or missing data are not "differences", route those as usual. See [[feedback_dj_approve_once_then_execute]] and [[feedback_dj_sends_from_screens_not_hud]].
