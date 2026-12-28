---
name: project_newbooking_tile_counts_sched_requests
description: "Home \"New bookings\" tile count source + that it now also counts customer self-schedule day-requests (wsc.sched requested)"
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-28T21:06:32.208Z
---

The home-screen **"New bookings" tile** (`static/owner/v2_home.html`, WORK index 3) shows the count
returned by **`/owner/api/booking_requests` → `d.count`** (`routers/owner/booking_requests.py` →
`api_booking_requests()`). The tile file itself has NO count logic — it just reads that number, so
changing what that endpoint counts changes the tile with no tile-file edit.

**LIVE 2026-12-28 (dual-green, deploy e32593199):** that endpoint now counts TWO sources merged:
1. The original **Submitted request-SOs** (`_pending()` store — new-customer/price-review bookings), tagged `kind:'submitted'`, tap → the price-and-approve detail (`openDetail`).
2. **Customer self-schedule day-requests** — the `wsc.sched.<so>` config params with `state=='requested'` AND `is_card` (e.g. Bobbie SO 17412 "Wed Feb 10 afternoon"). New helper `_sched_requested()` uses the **IDENTICAL filter as `feed_live._sched_req`**, so the tile count == the HUD "set the time" card set. Tagged `kind:'sched'` + an `href` → `v2_job.html?open_so=<id>&rs_date=<d>&rs_win=<win>` (booking kind) or `?open_so=<id>` (portal kind); `v2_booking.html` taps those rows straight to the job (prefilled to set the time), not the approve detail. **Dedup by so_id** (a SO that is both counts once, Submitted wins).

**Why it mattered:** before this, a self-schedule day-request drove only the HUD card and was invisible to the tile — DJ couldn't tell from the home screen that a customer had picked a day. See [[project_sched_same_day_sibling_confirm]] / [[project_request_confirm_flow]] for the request flow itself.

**Count + card both clear on ONE booking action (verified firsthand):** when DJ books the requested day via the owner day-planner (`POST /api/schedule/reschedule` → `schedule_odoo_so`), `scheduler.py` (~line 1855) sets `wsc.sched.<so>='{}'` AND (~1859/1860) `delete_item('sched_req:<so>')`. Both the tile's `_sched_requested()` and `feed_live._sched_req` read the SAME `state=='requested'` flag, so clearing it drops the count AND removes the card together — no extra tap. The same `'{}'` reset also fires on `postpone_odoo_so` (~1482).

**Odoo cost:** the endpoint now always does +1 `ir.config_parameter.search_read(wsc.sched.%)`, plus (when ≥1 day-request) +1 batched `sale.order.read` + ≤1 batched `res.partner.read` for addresses. No per-row fetch.

**Open options (DJ's call, not built):** narrow the tile to booking-page picks only (drop `kind=='portal'`); add a visual tag so a day-request row looks different from a Submitted row.
