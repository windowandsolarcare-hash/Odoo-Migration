---
name: project_hold_promote_on_ack_and_book_button
description: "DJ 2026-12-21 approved: sending the Stage-0 acknowledgement promotes a maintenance hold to a real Scheduled job (revert to hold on different-day/can't-make-it); plus a \"Book this hold\" button on v2_job."
metadata:
  node_type: memory
  type: project
  originSessionId: 50c3f0f1-7139-4225-841d-cfe0e4699b31
  modified: 2026-12-22T04:22:08.276Z
---

Maintenance holds (Submitted draft SOs auto-made at invoice by frequency + city day) never became real jobs: the ack, the "I'll be there" reply, and the v2_job Reschedule/Reserve all left them as drafts. The only exit was the customer booking via the offer link. DJ's original vision (see [[project_maintenance_lifecycle_comms]]) was that the acknowledgement locks the visit in.

DJ approved on 2026-12-21 (Lead → Specialists build):
1. Sending the acknowledgement promotes the hold to sale/Scheduled on its date. If the customer picks "different day" or "can't make it," it reverts to a hold and DJ gets a card.
2. A "📅 Book this hold" button on v2_job promotes in place (same date or a new one), then opens a pre-filled confirmation for DJ to send.

Both run an overlap check first, and the system sends no texts. There was also a stale "confirmed" flag from the Aug 8 ok-reply backfill (Carlos Esparza 17424 showed "notice sent, confirmed" with no real ack). Audit and clear those.

**Why:** holds are "not actually scheduled, more of a hold" (DJ), and confirmed holds weren't on the daily list.
**How to apply:** never tell DJ that the ack alone books a job until this ships. Before then, a hold becomes real only through the booking link.
