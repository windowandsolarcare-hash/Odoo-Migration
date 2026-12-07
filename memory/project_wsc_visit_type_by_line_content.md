---
name: project_wsc_visit_type_by_line_content
description: "W&SC window visit TYPE = line CONTENT (product 141 in+out / 103 outside), NEVER the SO job-type label; real price is on the customer's past LINES, not product.list_price"
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-07T21:48:58.446Z
---

Window-cleaning visit TYPE and its price must be read from the SALE-ORDER LINES, never from the SO's job-type text label (`x_studio_x_studio_x_studio_job_type`) and never from the product catalog's list_price.

**The two visit products (verified 2026-12-07):**
- **OUTSIDE-only** = `product_id 103` "Outside Windows And Screens" — customer price ~**$115** (was ~$100 pre-2026).
- **IN+OUT** = `product_id 141` "Windows In & Out - Full Service" — ~**$230**. ★ It is a SINGLE combined line item, NOT outside($115) + a separate inside line. There is no distinct "inside-work line" to isolate — an in+out job is the one 141 line.
- **Tip** = `product_id 2` — one-time gratuity; EXCLUDE from type detection and NEVER clone onto a future job.

**Two traps this encodes:**
1. **The SO job-type LABEL is unreliable.** SO **265085** (Norman Woodel, Dec 4 2026) is a genuine $230 in+out (its line is product 141) but was LABELED "Outside Windows and Screens." So classify by line content, not the label. (The set_service label-only fix 2026-12-07 exists precisely so a billed job's stale label can be corrected — see [[feedback_display_implies_crud_parity]].)
2. **product.list_price is NOT the customer's price.** Catalog base: 141 list_price = **$100**, 103 = **$65** — both WRONG vs the real $230/$115. The real price lives on the customer's own past job LINES. NEVER price a visit from list_price; clone the matched past job's non-tip priced lines verbatim, and if the customer has no prior job of the chosen type, do NOT invent a price (surface it for DJ).

**Detection rule (how to apply):** in+out if any service line is product 141 (or name has "in & out"/"full service"/"inside"); else outside if product 103 (or name "outside" w/o "inside"); ignore tip. Primary signal = product_id; name is secondary; the SO label is never a signal.

**Where used:** `routers/owner/new_job.py` seasonal next-visit — `_nv_line_type` / `_nv_source_job` (P1, 2026-12-07) + the cadence seasonal pattern (P2: `wsc.cadence.<pid>` optional `seasonal` block, enabled via `POST /owner/api/maint/cadence/set`). The next-visit card at pay-in-full close-out lets DJ pick the next visit's day + type; in+out clones from the matched past job and SETS the label to the chosen type (never copies a stale one). Related: [[feedback_root_cause_not_just_instance]], [[feedback_no_guessing_on_fields]].
