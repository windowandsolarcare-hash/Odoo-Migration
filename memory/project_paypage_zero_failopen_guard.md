---
name: project_paypage_zero_failopen_guard
description: The customer pay page (api_zelle_pay) derives the amount LIVE from the SO and used to fail-OPEN to a payable $0; guarded 2026-12-17.
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-18T01:50:08.268Z
---

The Zelle/card pay page `api_zelle_pay` (routers/owner/payments.py; served to the short link `wscare.pro/pay/<z-token>` via main.py `/pay/{token}` kind='z', and the long `/owner/api/zelle/pay?so_id=` route, both public/whitelisted) derives the amount **live** from the SO each time it's opened — the token carries only the SO id, never an amount. Two ways it would show a payable **"Total due $0.00"**:
1. **No priced line yet / zeroed** — the SO genuinely has `amount_total <= 0` (job opened before it was priced, or its price line removed). The page honestly showed $0.
2. **Fail-OPEN on an Odoo read error** — the SO read was wrapped in a broad `try/except: pass` with `total` pre-initialized to 0, so a 429/busy/timeout (the throttling we've fought) made a real priced job render as a payable $0. The "Pay by card" button then posts that $0 as the checkout amount.

**Fix shipped 2026-12-17** (commit 0515ef12, deploy live): a two-branch guard right after the SO read in `api_zelle_pay` — (a) read errored → fail **CLOSED** with a soft 503 "One moment… couldn't load, refresh/call us" page, never a payable $0; (b) read OK but `total <= 0` → neutral "No balance due" empty-state. A priced job is untouched. Additive only (no line removed). The SEND path `specialist_billing._zelle_request_core` was already `amount<=0`-guarded (can't preview or text a $0 link), and a z-token can only be minted there — so no $0 link can be *created* or *sent*; this hardens only the *render* path for a link opened/stale before pricing.

**Why:** a payable $0 on a money surface is a real money-safety defect even when no customer received the link. **How to apply:** any customer-facing money page that derives its amount live must fail CLOSED (soft error), never default a swallowed read error to $0; and must empty-state an unpriced/zero SO instead of inviting a $0 payment. Ties to [[project_payment_path_no_timeout_502_donna]] (payment-path money safety) and the Odoo rate-relief work (429s are the fail-open trigger). Verify payment facts in Odoo before concluding — SO 004863 looked like a $0-SO bug but its price was simply added hours after the link was opened.
