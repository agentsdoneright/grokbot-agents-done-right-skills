---
name: Reconcile Bank Statement Test for December
version: 1.1.0
description: >-
  Version 1.1.0. Use when the user wants Reconcile Bank Statement Test for
  December (sample next-month reconcile after November Update). Runs
  bookkeeping-test Phase 4 (December bank-statement.csv + Dec recon inbox/sent
  EMLs, keep Cobalt/Lumen/Northpeak unpaid fixtures listed), then Reconcile Bank
  Statement (Import → Categorise → Match → Find Unpaid Invoices) against
  statement month 202412 — including prior-month Lumen unpaid settlement into
  December Expenses. Prefer this over running Phase 4 and live skills
  separately. Requires Update Bank Statement Test (or Phase 3) first.
---
# Reconcile Bank Statement Test for December

Orchestrator for the December next-month segment (lookup carryover from November + new missing Orbit/Cascade rows). Read profile; load Drive / Sheets as the child steps require. Gmail is unused while the session is active — do not load or probe it.

Run **continuously** through staging and reconcile — no mid-run chat handoffs or Logs Sheet flushes after Phase 4 or each child skill. Optional short `milestone` labels (e.g. `phase4_staged`) may go to local JSONL only. Action logs follow [`rules/action-recording/action-recording.md`](../../rules/action-recording/action-recording.md) (JSONL as actions happen; Logs Sheet once at end of this outermost run, before the final Report).

## Prerequisite

Session file `{workspace.local_path}/bookkeeping-test-session.yaml` must be `active` with `phase` ≥ 3. If missing, **stop** and tell the operator to run **Update Bank Statement Test** (or Phase 3) first.

## Steps

1. **Stage Phase 4** — follow [`bookkeeping-test.md`](bookkeeping-test.md) **Phase 4** fully (folders, copy `skills/bank-reconciliation/test-data/202412/bank-statement.csv` into Extracts `202412`, write session with `statement_month: "202412"`, `today: "2024-12-20"`, Dec inbox/sent + Cobalt/Lumen/Northpeak paths). Do not stop for the operator after staging; continue.
2. **Reconcile** — read and follow [`../bank-reconciliation/reconcile-bank-statement.md`](../bank-reconciliation/reconcile-bank-statement.md) (Import → Categorise → Match invoices → Find Unpaid Invoices). Child skills honour the active test session (December statement month); Reconcile runs nested (no per-child chat). Import should create a new `Y202412` workbook and overlay lookup tabs from the November sheet when present.
3. **Report** (once, after the full chain; Sheet flush first per action-recording, then chat):
   - Share the **December reconciliation spreadsheet link** (never invent a Drive URL). If unavailable, tell the operator how to open it under Accounts / `2024` / `Y202412`.
   - Give plain-language “look here” bullets aligned with [`expected-results.md`](expected-results.md) § After Phase 4 (e.g. new Dec workbook; Categories / Counterparties **and open unpaid rows** carried from November at Import; repeating merchants categorised and matched from Dec EMLs; **Lumen** `LA-3301` −$156.40 settled — Dec Bank Invoice linked, Nov Unpaid cleared, PDF under Dec Expenses; Summary Missing Expense for **Orbit Supplies** and **Cascade Couriers**; Gmail unused).
   - Note that Orbit / Cascade missing rows are intentional (no fixture email). Sample PDFs for **manual chat attach** live under `skills/bank-reconciliation/test-data/manual-invoices/` on the public repo; the guided demo coaches download links after this step.
   - Point at that checklist section for a fuller verify list.
   - If this run is **not** inside the guided demo, tell the operator they may optionally attach the Orbit / Cascade sample PDFs, then leave test mode when finished with the sample.

Do not invent amounts or invoices. Do **not** auto-match the December manual-invoices PDFs (they are not in `inbox_emls` / `sent_emls`).
