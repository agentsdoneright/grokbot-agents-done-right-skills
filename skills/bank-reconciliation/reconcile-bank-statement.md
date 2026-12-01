---
name: Reconcile Bank Statement
version: 1.1.5
description: >-
  Version 1.1.5. Use when the user wants to reconcile a bank statement in one go
  (Reconcile Bank Statement, monthly reconcile, full bank reconciliation): run
  Import bank CSV, then Categorise bank data, then Match invoices, then Find
  Unpaid Invoices on the same month sheet. Does not stage test fixtures — for
  sample data use Reconcile Bank Statement Test (or Reconcile Bank Statement
  Test for December). If a bookkeeping test session is already active and the
  request is not clearly a Test/Demo run, inform the operator and ask whether
  to disable test mode before continuing. Find Unpaid Invoices alone remains
  available for unpaid-only reruns.
---
# Reconcile Bank Statement

Thin wrapper: run these skills **in order** on the same statement month. Read each skill file and follow it fully before starting the next. Run the chain **continuously** — no mid-run chat handoffs between children.

## Test session gate (before the child chain)

At the start, check `{workspace.local_path}/bookkeeping-test-session.yaml`.

1. If the file is missing or `active` is not true → continue with the live chain below (resolve the statement month from the operator as usual).
2. If `active` is true **and** this is clearly a **test/demo** run → **do not** warn or ask; leave the session for the child skills (do not rewrite phases). Treat as test/demo when **any** of these apply:
   - The operator’s message includes “Test”, “Demo Test”, “sample data”, or a clear equivalent (e.g. `Run Reconcile Bank Statement Test`, `Run Reconcile Bank Statement Test for December`, `Run Reconciliation Demo Test`)
   - This skill is nested under [`../bookkeeping-test/reconcile-bank-statement-test.md`](../bookkeeping-test/reconcile-bank-statement-test.md), [`../bookkeeping-test/reconcile-bank-statement-december-test.md`](../bookkeeping-test/reconcile-bank-statement-december-test.md), [`../bookkeeping-test/update-bank-statement-test.md`](../bookkeeping-test/update-bank-statement-test.md), or a [`../bookkeeping-test/guided-demo.md`](../bookkeeping-test/guided-demo.md) segment
3. If `active` is true **and** it is **not** a test/demo run → inform the operator in plain language that they are still in **test mode** (fixture statement month, fixed Config **Today**, local sample emails instead of live Gmail). Ask whether to disable it (buttons if available):
   - **Yes, disable test mode** → follow **Leave test mode** in [`../bookkeeping-test/bookkeeping-test.md`](../bookkeeping-test/bookkeeping-test.md), then continue this Reconcile run as **live** (resolve the real statement month from the operator).
   - **No, keep test mode** → continue with the session still active; child skills honour it.

## Child skills

1. [`import-bank-csv.md`](import-bank-csv.md) — folders, sheet, paste CSV only  
2. [`categorise-bank.md`](categorise-bank.md) — Date / Counterparty / Category / Credit / Debit + reference tabs  
3. [`match-invoices.md`](match-invoices.md) — expense/revenue matching + Summary + handback  
4. [`../unpaid-invoices/unpaid-invoices.md`](../unpaid-invoices/unpaid-invoices.md) — Unpaid Expense / Unpaid Revenue Summary tables  

Child skills are **nested** here: skip each child’s chat Report / “run next skill” handback; optional short `milestone` labels may go to local JSONL only. Action logs follow [`rules/action-recording/action-recording.md`](../../rules/action-recording/action-recording.md) (JSONL as actions happen; Logs Sheet once at end of this outermost run, before the final handback).

**Final handback (once):** after step 4 completes, post one operator-facing summary in chat (sheet link + import / categorise / match / unpaid counts and highlights). Do not invent amounts or invoices.

**Operator tone:** keep the final handback non-technical. Do **not** mention Apps Script or `.gs` files. Include unpaid counts / unpaid table highlights from step 4 in the final summary.
