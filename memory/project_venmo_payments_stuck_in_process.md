---
name: project_venmo_payments_stuck_in_process
description: "Venmo journal j29 has NO outstanding-receipts account → every Venmo payment posts no journal entry, sits in_process, invoice stays in_payment with FULL residual. Zelle/Chase j6 clears fine."
metadata:
  node_type: memory
  type: project
  originSessionId: 302ce5a8-bb37-43ee-9e84-99f6abb5dd84
  modified: 2026-12-21T07:33:27.961Z
---

Found 2026-12-21 by Accounting (read-only). Venmo journal j29's payment method lines (46 Manual, 47 Batch) have `payment_account_id = False`, so in Odoo 19 a Venmo `account.payment` creates NO move (`move_id=False`). It stays `state=in_process` and waits for a Venmo bank-statement line, but j29 has 0 statement lines (no feed). The linked invoice shows `payment_state='in_payment'` while `amount_residual` stays the FULL amount. Chase j6 lines use 101403 Outstanding Receipts / 101401 Chase, so Zelle payments go straight to paid with $0 residual.

As of 2026-12-21 all 5 Venmo payments ever recorded are stuck: PAY00041–45, $1,530 total (INV 02566, 02602, 02614, 02627, 02639).

**Why:** DJ's Venmo→Chase transfer is a lump sum on j6 and will NOT match these payments, so they never clear on their own.
**How to apply:** Anything that sums `amount_residual` without a `payment_state` filter counts these as owed. Known cases: `catchup.py` ~L220 "Owes $X" card, Odoo aged receivables, and Odoo follow-ups. The portal, voice and memory_pointers screens filter on not_paid/partial, so they're safe. Fix = set an outstanding-receipts account on the j29 method lines, then reset and re-post the 5 payments. That's a money-adjacent config change: Lead/Operator, with DJ's OK, never raw-written by Accounting. Related: [[project_paid_without_payment_record]], [[project_stripe_payments_not_reconciled_to_odoo]].
