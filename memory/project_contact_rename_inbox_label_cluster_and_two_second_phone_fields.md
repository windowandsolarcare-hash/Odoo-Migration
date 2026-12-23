---
name: project_contact_rename_inbox_label_cluster_and_two_second_phone_fields
description: "Contact rename now propagates to inbox thread labels across the partner's family cluster; res.partner has TWO second-phone fields and the app reads only one."
metadata:
  node_type: memory
  type: project
  originSessionId: c357000c-2b48-423f-90ce-2e1b8f1f9669
  modified: 2026-12-23T01:07:20.612Z
---

Shipped 2026-12-22 (Specialists build, Lead QC). Two durable facts from the Jim Hayner relabel.

## 1. res.partner has TWO "second phone" fields — the app reads only one
- `x_studio_x_studio_second_phone` ("Second Phone") — the field the inbox/SMS code reads.
- `x_studio_secondary_phone` ("Secondary Phone") — a SEPARATE field that also holds real numbers, which the app did NOT read.
Jim Hayner (23251): `phone`=5093017040, `x_studio_secondary_phone`=5093017038, `x_studio_x_studio_second_phone`=EMPTY. So his 2nd number lived only in the field nothing read.
**Why it matters:** `_norm` + any partner→numbers resolver that reads only `phone`+`x_studio_x_studio_second_phone` will SILENTLY miss a number stored in `x_studio_secondary_phone`. A wrong/missing field name doesn't crash — the Odoo read just returns nothing for it, so the feature ships inert for those customers.
**How to apply:** when resolving "all of a contact's phone numbers," read ALL THREE: `phone`, `x_studio_x_studio_second_phone`, `x_studio_secondary_phone`. Ties to [[feedback_no_guessing_on_fields]].

## 2. A contact's texts can be split across a FAMILY CLUSTER of partner records
Jim's two threads were owned by two different partner records: conv 5093017040 → partner **24970** ("153 Yale Dr", a **Property** child, `parent_id`=23251); conv 5093017038 → partner **23251** (the person). Same person, two records (person + its property child), numbers spread across both.
**Why it matters:** a resolver keyed on one partner_id, or a clobber guard that refuses any conv whose `partner_id != the renamed pid`, relabels NOTHING here (7040 "owned by" the child is skipped; 7038 missed via the field gap above).
**How to apply — `relabel_partner_threads(pid, new_name)` in sms.py:** builds a FAMILY CLUSTER = renamed partner + `parent_id` + children (`res.partner where parent_id==pid`); reads all three phone fields on every member; relabels a conv whose `partner_id` is unset (stamps it) OR is ANY id in the cluster; refuses+reports only an owner OUTSIDE the cluster (stranger on a shared/recycled number). Label-only via `_conv_set`; override of the person-set-label guard is scoped to this path. Wired into `/owner/api/customer/edit` (brain.py) on a name change (best-effort), plus one-shot repair `GET /owner/api/inbox/relabel_partner?partner_id=&dry=1` (owner-cookie/CRON, reads name from Odoo). pg_on()=False → writes `wsc.sms.conv.<norm>`.
**Still open (DJ call):** `_partner_norms` has the SAME two blind spots → 7038 relabels but does NOT merge into Jim's unified `?open` thread. Unifying the two second-phone fields + widening the merge was deferred. See [[project_inbox_thread_cache_label_staleness]] (the `?c=` last_ts label-staleness + `_fresh_label` fix from the same ship) and [[feedback_verify_config_premise_before_building]] (verify the live DATA shape, not just the field name, before blessing a resolver).
