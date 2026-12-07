---
name: project_cvgallery_printify_pod
description: "CV Gallery (DJ's Shopify store) fulfills print-on-demand through PRINTIFY (confirmed by DJ 2026-12-07, 'remember for good'). Printify prints on flat stock (incl. metal = UV-printed rectangle), it does NOT laser-cut silhouettes — so a Printify metal sign is a printed rectangular image, not a cut shape."
metadata:
  node_type: memory
  type: project
  originSessionId: 9e757d4b-c2ad-4e84-9c81-2f3aa11f1c2e
  modified: 2026-12-07T19:44:26.343Z
---

**CV Gallery is DJ's own company — a Shopify store — and its print-on-demand fulfillment runs through PRINTIFY.** DJ confirmed this explicitly 2026-12-07 ("Printify is the one, please remember for good"). When DJ says "my POD", "our dropshipper", "the CV Gallery printer", or "fulfill through my store" → that means **Printify**. Don't re-ask.

**Why it matters for Design — Printify PRINTS, it does NOT laser-cut.** Printify's metal product is a **Metal Art Sign / metal print**: a flat rectangular aluminum panel with the artwork **UV-printed** (or sublimated) onto it. That is a completely different deliverable from B2Sign's **laser-cut metal silhouette**:
- **Printed (Printify):** the file is a high-resolution raster image (PNG/JPG, ~300 DPI at final size → 24×12 in = 7200×3600 px) or a print-ready PDF, composed on the full rectangle. **Keep ALL fine detail. Color allowed. Background/border/text allowed. NONE of the laser-cut rules apply** — no 3.5mm minimum feature, no bridges/islands, no single compound path, no cut-proofing/hole-removal.
- **Laser-cut (B2Sign):** the file is a vector compound path (filled or stroke-only), outermost path = sign outline, interior = cut-outs, 3.5mm min feature, bridges to islands. That's the crisp hole-removal pipeline we built — only for B2Sign, which went out of stock.

So: a sign going through CV Gallery/Printify should be built as a **printed rectangular image at full detail**, NOT the cut-vector version. Decide per job which fulfiller before prepping the art.

**Pricing:** Printify "Metal Art Sign" lists "from ~$13.80" ($10.30 with Printify Premium) — that's the smallest size. Exact 24×12 (or any size) price + the assigned print provider only show inside DJ's Printify account when the size is selected. I don't log into DJ's accounts, so DJ reads the real per-size cost in Printify.

Related: the bear+pines sign project — the crisp cut-ready file was for B2Sign; for Printify it should be reworked as a full-detail printed rectangle. [[project_nbhof_data_driven_card_rebuild]] is unrelated (NBHOF plaque cards, Saunders Printing).
