---
name: Update Bank Statement Test
version: 1.3.4
description: >-
  Version 1.3.4. Use when the user wants Update Bank Statement Test. Runs
  bookkeeping-test Phase 3 (stage bank-statement-with-payment.csv into Extracts),
  then Import bank CSV, Categorise bank data, Match invoices, and Find Unpaid
  Invoices. Does not run Reconcile Bank Statement as a single wrapper. Requires
  Reconcile Bank Statement Test (or Phase 2) first. After this segment, the
  optional next paste is Reconcile Bank Statement Test for December.
---
# Update Bank Statement Test

Orchestrator for the payment-CSV segment (settle Cobalt Debit + Northpeak Credit; Lumen remains grace-pending).

Run **continuously** through Phase 3 staging and Import → Categorise → Match → Find Unpaid — no mid-run chat handoffs or Logs Sheet flushes after staging or each child. Optional short `milestone` labels (e.g. `phase3_staged`, `import_complete`) may go to local JSONL only. Action logs follow [`rules/action-recording/action-recording.md`](../../rules/action-recording/action-recording.md) (JSONL as actions happen; Logs Sheet once at end of this outermost run, before the final Report).

## Prerequisite

Session file `{workspace.local_path}/bookkeeping-test-session.yaml` must be `active` with `phase` ≥ 2. If missing, **stop** and tell the operator to run **Reconcile Bank Statement Test** (or Phase 2) first.

## Steps

1. **Stage Phase 3** — follow [`bookkeeping-test.md`](bookkeeping-test.md) **Phase 3** (copy payment CSV into Extracts only; do not edit the sheet here). Continue without a chat handoff.
2. **Import** — [`../bank-reconciliation/import-bank-csv.md`](../bank-reconciliation/import-bank-csv.md) (nested: skip chat Report).
3. **Categorise** — [`../bank-reconciliation/categorise-bank.md`](../bank-reconciliation/categorise-bank.md) (nested: skip chat Report).
4. **Match invoices** — [`../bank-reconciliation/match-invoices.md`](../bank-reconciliation/match-invoices.md) (attach invoices to Bank rows, including the new Cobalt Debit and Northpeak Credit when matched; refresh Summary; nested: skip chat Report).
5. **Find Unpaid Invoices** — [`../unpaid-invoices/unpaid-invoices.md`](../unpaid-invoices/unpaid-invoices.md) (Cobalt and Northpeak should settle; Lumen stays grace-pending; nested: skip chat Report).
6. **Report** (once, after the full chain; Sheet flush first per action-recording, then chat):
   - Share the **target reconciliation spreadsheet link** (never invent a Drive URL).
   - Give 3–6 plain-language “look here” bullets aligned with [`expected-results.md`](expected-results.md) § After Phase 3 (e.g. Cobalt Debit + Northpeak Credit imported and matched; Cobalt dropped from Unpaid Expense; Northpeak dropped from Unpaid Revenue; Lumen still pending with grace Note; Metro Parking stays off Missing when Notes still say no invoice needed; Summary refreshed; Gmail unused).
   - Point at that checklist section for a fuller verify list.
   - If this run is **not** inside the guided demo, say the November sample path is complete and the optional next paste is: `Run Reconcile Bank Statement Test for December`. If the operator is mid–guided demo, the guided-demo skill owns Step 3 / finale messaging.

Do **not** run [`reconcile-bank-statement.md`](../bank-reconciliation/reconcile-bank-statement.md) as a wrapper in this bundle — run Import, Categorise, and Match as separate steps above.
