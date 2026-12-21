---
name: project_odoo_action_draft_needs_cancel_first
description: Odoo sale.order action_draft NO-OPS on a confirmed order — must action_cancel first; re-read state before claiming a transition worked
metadata:
  node_type: memory
  type: project
  originSessionId: 4e67b763-0811-48ad-9309-a03b9da13378
  modified: 2026-12-21T08:32:02.499Z
---

**Odoo `sale.order`: `action_draft` NO-OPS on a CONFIRMED order (state 'sale'/'done').** You cannot draft a confirmed SO directly — `action_draft` alone silently does nothing (no exception). To revert confirmed → draft you MUST `action_cancel` FIRST, then `action_draft` (sale → cancel → draft).

Bit `return_to_hold` (scheduler.py) 2026-12-21: it called `action_draft` alone on a confirmed job → the draft no-opped, only the follow-up `write` landed → Lisa 17707 ended **state='sale' + workiz_status='Submitted'** (half-done: still on the schedule, not on the holds board). Root = reused brain.py's revert pattern but dropped its leading `action_cancel`.

**Proven pattern** (brain.py ~514-517 does cancel→draft→write→confirm; scheduler.py return_to_hold now does cancel→draft→restore):
- `action_cancel` → `action_draft` → write (workiz_status + date_order).
- `action_confirm` RESETS `date_order` to now() — always capture the old `date_order` BEFORE the dance and re-write it after.
- **RE-READ state after any transition and gate success on the ACTUAL state** (`state=='draft'`), never assume the call worked. return_to_hold's success gate: `state=='draft' AND no dance-exception AND workiz_status=='Submitted'`, else SAFE-ABORT = recover to the original confirmed state (so a failed transition never strands the job cancelled/off-schedule). Ties [[feedback_odoo_verify_content_not_status]].

Lisa 17707 is REPAIRED by the fixed return_to_hold (guards pass → cancel→draft→Submitted+date → state=='draft' → ok), gated behind a dummy happy-path test before real use.
