# Odoo quirks & fields — memory index

- [project_odoo_sale_draft_needs_cancel_first.md](project_odoo_sale_draft_needs_cancel_first.md) — ★ action_draft is a NO-OP on a confirmed (state='sale') order — sale→draft needs action_cancel FIRST (canonical: brain.py:514-517 cancel→draft→confirm). return_to_hold dropped the cancel (reuse-simplification) → Lisa 17707 stuck sale+Submitted. ALWAYS re-read state after a transition RPC (can silently no-op); byte-QC won't catch it → happy-path RUN state-change endpoints before live. Stuck signature: (sale, Submitted).

- [project_resolve_pid_formatted_phone.md](project_resolve_pid_formatted_phone.md) — ★ Odoo `['phone','like','<bare 10 digits>']` is a %substring% match that MISSES formatted stored phones ((818) 324-3749, 760-458-9647 — ~20/1613). Resolve phone→partner on the NORMALIZED value (last-4 candidate fetch + Python `_norm_phone`==). Caused Gordon's "No customer on file"; fixed followups._resolve_pid (c310dd53).

- [project_accept_to_job_amount_override.md](project_accept_to_job_amount_override.md) — accept_to_job_core (quotes.py) now takes optional amount_override (agreed/rounded price on accept, parity w/ send_quote) by REUSING brain._apply_quote_override; honors refusal; single-windows-line only (add-ons refuse). ★ x_studio_x_studio_pricing_snapshot is a TEXT memo, NOT the quote amount — job carries the number via the windows line price_unit→amount_total, never a snapshot write. Commits ca1c9d52 / 1e604df7 / a16ae471.

- [project_ok_to_text_is_selection_not_bool.md](project_ok_to_text_is_selection_not_bool.md) — `x_studio_x_studio_ok_to_text` (res.partner) is a Yes/No SELECTION, NOT bool — a raw bool 500s Odoo. UI sends 'Yes'/'No' strings; API callers may send a bool. Fixed /owner/api/intake/property (new_job.py, c6beb100) to coerce. Trap: naive `'Yes' if v else 'No'` breaks on string 'No' (truthy). Don't hand any x_studio_* selection a bool.

- [project_app_payments_outstanding_acct100_unreconcilable.md](project_app_payments_outstanding_acct100_unreconcilable.md) — ★ MONEY/systemic: `_execute_payment` pml 6/7/8 → payment_account_id=100 "Chase Checking" (reconcile=FALSE) not 103 "Outstanding Receipts" (reconcile=TRUE) → every app payment double-debits Chase + can NEVER bank-reconcile. Blocks matcher MODE A. Reconcile API = `account.bank.statement.line.reconcile([[id],[{'id':aml_in_103}]])` (move-line level, no widget). Fix = Accounting+DJ call.

- [project_wsc_odoo_opening_balances.md](project_wsc_odoo_opening_balances.md) — ★ W&SC migration imported FULL transactions, not a 1/1/2025 opening-balance entry. Bank/AR derive OK; credit-card balances, real loan payoff, fixed assets MISSING. No tax impact (cash-basis Sch C). Pull card/loan 12/31/2024 balances → Operator posts opening JE.

- [project_quote_line_clobber_fix.md](project_quote_line_clobber_fix.md) — ★ MONEY/DATA: quote-line writes must target ONLY the windows line (product_id ∈ {141 IN_OUT, 103 OUTSIDE}) + PRESERVE siblings — never blanket-zero/clear all priced lines. Fixed 2026-09-28: _replace_quote_line (EDIT) + accept_to_job_core (ACCEPT) were dropping added services ($350→$221). Accept now PRESERVES existing lines (DJ's rule). Constants: IN_OUT=141, OUTSIDE=103.

- [project_odoo_get_param_returns_false_unset.md](project_odoo_get_param_returns_false_unset.md) — ir.config_parameter get_param returns bool `False` (NOT None/'') when a key is UNSET → a default-safe flag must treat False as "unset" or an unset flag misreads as 'false'/OFF. Caught in tech collect-only test mode.

- [project_memory_read_fail_open_phantom_empty.md](project_memory_read_fail_open_phantom_empty.md) — A37 scare: memory_store `_load` `except:return []` swallowed a transient Odoo 429 → DJ's 61 decisions rendered "No decisions yet" = looked like a wipe, data was fine. User-facing reads must distinguish ERROR from EMPTY (retry-state, not "nothing yet") + migration read must retry+verify count>0. Same fail-open family as the money-allowlist.

- [project_stripe_payments_not_reconciled_to_odoo.md](project_stripe_payments_not_reconciled_to_odoo.md) — Stripe card charge can succeed but NOT reconcile to Odoo (invoice stays not_paid, no account.payment). Find it by amount+date, NOT name/email (billing name misspelled, email=business email). Key: Drive Saunders Vault + C:\Users\dj\_stripe_key_val.txt.

- [project_money_decision_allowlist.md](project_money_decision_allowlist.md) — Any "does customer owe?" / Pay-now / auto-charge decision MUST allowlist owed states (`payment_state IN ('not_paid','partial') AND residual>0`), never denylist — a denylist fails OPEN and billed already-paid Blair. Same shape as the company_id fail-open.

- [project_shared_address_dedupe.md](project_shared_address_dedupe.md) — shared/addresses.py = the ONE place "same address" is decided (Workiz dup properties). DISPLAY-only, never merge Odoo records. Validated on all 1,539 records: zero false merges.

- [project_company_guard_enforce_at_resolver.md](project_company_guard_enforce_at_resolver.md) — Enforce company_id in [1,False] at the RESOLVER, not per-caller: a bare partner_id path rendered a Saunders customer a full W&SC portal. company_id FAILS OPEN (W&SC is mostly False).

- [project_res_partner_no_mobile_field.md](project_res_partner_no_mobile_field.md) — res.partner has NO `mobile` field in Odoo 19; one bad name in a `fields` list fails the WHOLE read, so a real record looks 'not found'. Use `phone`.

- [project_x_odoo_contact_id_is_integer.md](project_x_odoo_contact_id_is_integer.md) — crm.lead x_odoo_contact_id is an INTEGER field (bare partner id), NOT a many2one — never subscript it `[0]`. Fixed reactivation/book 'int not subscriptable' crash 2026-08-13.

- [project_confirmed_so_line_edit.md](project_confirmed_so_line_edit.md) — Editing order_line on a CONFIRMED SO: Odoo FORBIDS removing lines (no (5,0,0)/(2,)/(3,)) → update in place + zero leftovers; AND writing qty without price_unit recomputes price → always send price_unit. Fixed /api/job/lines 2026-08-05.

- [project_quote_line_note_and_quotes_shadow.md](project_quote_line_note_and_quotes_shadow.md) — Quote SO = clean product-name priced line + a display_type='line_note' line holding the [Render Quote Tool]+__QUOTE_JSON__ blob (detection/round-trip). quotes.py is DEAD — shadowed by dashboard.py (included first); edit quote logic in dashboard.py ONLY.

- [project_odoo19_no_mobile_field.md](project_odoo19_no_mobile_field.md) — res.partner has NO `mobile` field in Odoo 19 (merged into `phone`). Reading it raises "Invalid field 'mobile'" and fails the WHOLE read() call, not just that field.

- [project_frequency_service_architecture.md](project_frequency_service_architecture.md) — Frequency+Type-of-Service live on SO / property / contact. WORKIZ=master; property+SO mirror down (Phase 4). Property=reliable value; SA955 rolls SO→property. Display now falls back SO→property (so_full 4069bbb) so header never shows false "Unknown". res.partner has NO 'mobile' field.

- [project_accounting_master_plan.md](project_accounting_master_plan.md) — READ FIRST for any accounting work. Strategy (QB accurate thru 2024 → Odoo forward, opening balance bridges to reality).
- [project_awp_vendor_setup.md](project_awp_vendor_setup.md) — Active Window Products in Odoo: vendor 26936, Customer ID 55145, Resale tax-exempt fiscal position, 33 frame products imported, AWP Order…
- [project_awp_vendor_setup.md](project_awp_vendor_setup.md) — Active Window Products in Odoo: vendor 26936, Customer ID 55145, Resale tax-exempt, 33 frame products imported, order emails go to BOTH Jaime +…
- [project_categorize_bank_line_mechanic.md](project_categorize_bank_line_mechanic.md) — How-to mechanics: categorize bank line (re-point suspense line), retire dup (reverse w/ ORIGINAL date — date-bug!), re-point payment (doesn't…
- [project_hiring_video_interview.md](project_hiring_video_interview.md) — Hiring VIDEO interview cockpit (2026-06-17): live during call.
- [project_odoo_accounting_migration.md](project_odoo_accounting_migration.md) — FULL accounting migration plan: revenue from Odoo SOs + Workiz payment CSVs, expenses from QB CSV, opening balances from real accounts.
- [project_odoo_action_confirm_resets_date_order.md](project_odoo_action_confirm_resets_date_order.md) — Odoo action_confirm() resets date_order to now() — must write correct date back after confirming
- [project_so_numbering_post_workiz.md](project_so_numbering_post_workiz.md) — ★ DECIDED post-Workiz SO name = YY(service-year)+climbing 6-digit count (264935), set at create, sorts by year then counter. Old = Workiz SerialId zfill(6). ~38 stranded S00xxx maint jobs to clean up.
- [project_odoo_name_typos.md](project_odoo_name_typos.md) — Real example: "Jon Hamm" stored as "John Ham" in Odoo. Search must fuzzy-handle.
- [project_odoo_no_fuzzy_operator.md](project_odoo_no_fuzzy_operator.md) — Odoo has no fuzzy/similar operator. Just like/ilike substring.
- [project_odoo_so_name_format.md](project_odoo_so_name_format.md) — Odoo SO names are 6-digit zero-padded numbers, NO S prefix.
- [project_odoo_upsell_activity.md](project_odoo_upsell_activity.md) — Odoo native "Upsell" To-Do auto-created when timer hours > ordered qty.
- [project_owntracks_home_detection.md](project_owntracks_home_detection.md) — Ping-based home clock-out (reliable vs flaky geofence events).
- [project_personal_time_direct_odoo.md](project_personal_time_direct_odoo.md) — Create "Personal Time" calendar blocks directly in Odoo (skip Workiz): partner 24177, job_type "Personal Time", date_order=UTC start, write…
- [project_pricing_quote_strategy.md](project_pricing_quote_strategy.md) — Quote tool = quote.html (/owner/quote), per-pane model LINE_ITEMS (~L456): Reg/Over/2nd-Story panes $7/8/9, Reg/Over/Triple sliders $25/30/35 ×…
- [project_quote_tool.md](project_quote_tool.md) — READ FIRST when editing /owner/quote, /tech/quote, or /api/quote/*.
- [project_so_lines_zero_means_deleted.md](project_so_lines_zero_means_deleted.md) — Odoo blocks hard-delete of sale.order.line on confirmed SOs.
- [project_so_unlink_needs_cancel.md](project_so_unlink_needs_cancel.md) — 2026-04-27: Odoo blocks unlink on confirmed sale.order — must action_cancel first.
- [project_todo_models_in_odoo.md](project_todo_models_in_odoo.md) — READ FIRST when editing /api/todos or any to-do code. Two models act like to-dos: mail.activity (chatter reminders) + project.task with…
- [user_accounting_knowledge.md](user_accounting_knowledge.md) — DJ is comfortable with P&L, less so with balance sheet, not an accountant.
- [project_payment_journals_reality.md](project_payment_journals_reality.md) — all payments book into Chase journal 6; method bucket = MEMO text (_detect_payment_method), method journals are empty.
- [project_paid_without_payment_record.md](project_paid_without_payment_record.md) — migration-era invoices are paid with NO account.payment record; paid checks must trust invoice payment_state.
- [project_respartner_no_mobile_field.md](project_respartner_no_mobile_field.md) — res.partner has NO `mobile` field (only `phone`); reading mobile crashes. Phone lives on PERSON not PROPERTY → job/property screens need parent_id.phone fallback.
- [project_property_dedup.md](project_property_dedup.md) — Duplicate PROPERTY cleanup: use Odoo NATIVE base.partner.merge (moves posted invoices; manual write cant; cap 3/merge; deletes dupes). ~58 excess. Barry test DONE.
- [SO partner_id is the PROPERTY](project_so_partner_id_is_property.md) — ★ a job/SO partner_id is the property child (record_category=Property), NOT the person; person = parent_id. activeJob.partner_id is the property. intake endpoint now walks property→person.

- [project_odoo_api_key_rotated_2026-08-22.md](project_odoo_api_key_rotated_2026-08-22.md) — Odoo API key ROTATED 2026-08-22; old key 7e92… is DEAD (Access Denied); new key in Render env ODOO_API_KEY + local file, never committed.

- [project_customer_edit_endpoint.md](project_customer_edit_endpoint.md) — POST /owner/api/customer/edit (brain.py) = CANONICAL customer field edit (name/phone/email/street/city/zip): whitelist-only, refuses non-W&SC (company_id not in [1,False]), chatter audit-log. Operator/voice use THIS, never raw res.partner write.

- [project_res_partner_no_mobile_field.md](project_res_partner_no_mobile_field.md) — res.partner has NO `mobile` field here (writing it 500s). Secondary phone = x_studio_x_studio_second_phone (the one sms.py inbound matcher searches, ~65 pop) or x_studio_secondary_phone (spouse/2nd-contact + x_studio_secondary_name).
- [project_contact_rename_inbox_label_cluster_and_two_second_phone_fields.md](project_contact_rename_inbox_label_cluster_and_two_second_phone_fields.md) — ★ Resolving a contact's numbers → read ALL THREE phone fields (phone + both second-phone fields); a number in x_studio_secondary_phone is SILENTLY missed otherwise. A contact's texts can split across a FAMILY CLUSTER (person + property children, diff partner_ids). Rename→inbox-label now propagates across the cluster (relabel_partner_threads).
- [project_memory_store_load_failopen_looks_like_dataloss.md](project_memory_store_load_failopen_looks_like_dataloss.md) — Memory page "No decisions recorded yet" ≠ data loss: `_load` fails open to [] on any Odoo 429/error. Read the RAW ir.config_parameter blob first; fix = error≠empty + retry; migration must verify count>0.

- [project_payment_journal_routing.md](project_payment_journal_routing.md) — Payment→journal: VENMO→journal 29 (+inbound line 46, memo Venmo, reports "Venmo"); check/cash/zelle/credit→Chase(6) unchanged (Zelle NOT j19). payment_method_line_id is journal-specific. ALL live register sites listed (dashboard _execute_payment/record_check_payment/process_payment_with_sync + tech _METHODS); dead ones skipped. commit 641bc664.
- [project_chase_bankfeed_reconciliation_model.md](project_chase_bankfeed_reconciliation_model.md) — Chase j6 reconciliation model for the Stale-SOs retool: TWO worlds (app account.payment ALL reconciled-to-invoice vs raw bank.statement.line FEED ALL is_reconciled=False/unmatched). Deterministic per-SO branch = SO.invoice_ids→account.move.payment_state (paid/in_payment=close-out-only; no-invoice/not_paid=record-then-close). payment_state = the double-record guard. _execute_payment doesn't reconcile the feed line → dup-in-ledger + 201 unreconciled lines = recon gap. Matcher input = live bank.statement.line (not the CSV).

- [project_stripe_success_route_shadow.md](project_stripe_success_route_shadow.md) — ★ MONEY-PATH root cause: /api/stripe/success route-shadowed (dashboard.py bugged stub serves, payments.py robust one dead) + webhook backstop UNWIRED (no STRIPE_WEBHOOK_SECRET, no app endpoint in Stripe) → app-checkouts strand (Bob/Angela). Fix=un-shadow + webhook-live + anti-double-book vs Odoo provider. journal 6.

- [project_payment_paths_thread_capture.md](project_payment_paths_thread_capture.md) — 3 payment paths: dashboard _execute_payment (job-detail, threads 💵) · payments.py _stripe_record_and_close (Stripe self-pay→finalize_payment, now threads too, idempotent on payment_intent) · field.py _execute_payment = DEAD shadow twin. Timeline captures index=False + best-effort.
- [project_odoo_jsonrpc_adhoc_wrapper_argwrap.md](project_odoo_jsonrpc_adhoc_wrapper_argwrap.md) — ad-hoc Odoo JSON-RPC helper: pass domain/ids/param-key as ONE arg (don't double-wrap); get_param key is a string; read ids=[id] not [[id]].
- [project_intake_property_ok_to_text_selection.md](project_intake_property_ok_to_text_selection.md) — /api/intake/property 500s on ok_to_text=true; x_studio_x_studio_ok_to_text is a SELECTION field not bool. Omit it; Specialists to map truthy→selection string.
- [project_wsc_visit_type_by_line_content.md](project_wsc_visit_type_by_line_content.md) — window visit TYPE by LINE CONTENT (product 141 in+out ~$230 / 103 outside ~$115; tip=2), NEVER the SO job-type label (265085 is mislabeled); real price lives on the customer's past LINES, NOT product.list_price (catalog $100/$65 are wrong). Used by seasonal next-visit P1/P2 + set_service.
- [project_venmo_payments_stuck_in_process.md](project_venmo_payments_stuck_in_process.md) — Venmo j29 has no payment account → Venmo payments book NO entry, invoices stay in_payment w/ FULL residual (5 stuck, $1,530 as of 12-21); fix plan in review/venmo_payments_fix/PLAN.md.
