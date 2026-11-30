---
name: Reconcile Bank Statement
version: 1.1.3
description: >-
  Version 1.1.3. Use when the user wants to reconcile a bank statement in one go
  (Reconcile Bank Statement, monthly reconcile, full bank reconciliation): run
  Import bank CSV, then Categorise bank data, then Match invoices, then Find
  Unpaid Invoices on the same month sheet. Does not stage test fixtures — for
  sample data use Reconcile Bank Statement Test. If a bookkeeping test session
  is already active, the child skills honour it. Find Unpaid Invoices alone
  remains available for unpaid-only reruns.
---
# Reconcile Bank Statement

Thin wrapper: run these skills **in order** on the same statement month. Read each skill file and follow it fully before starting the next. Run the chain **continuously** — no mid-run chat handoffs between children.

1. [`import-bank-csv.md`](import-bank-csv.md) — folders, sheet, paste CSV only  
2. [`categorise-bank.md`](categorise-bank.md) — Date / Counterparty / Category / Credit / Debit + reference tabs  
3. [`match-invoices.md`](match-invoices.md) — expense/revenue matching + Summary + handback  
4. [`../unpaid-invoices/unpaid-invoices.md`](../unpaid-invoices/unpaid-invoices.md) — Unpaid Expense / Unpaid Revenue Summary tables  

Child skills are **nested** here: skip each child’s chat Report / “run next skill” handback; optional short `milestone` labels may go to local JSONL only. Action logs follow [`rules/action-recording/action-recording.md`](../../rules/action-recording/action-recording.md) (JSONL as actions happen; Logs Sheet once at end of this outermost run, before the final handback).

**Final handback (once):** after step 4 completes, post one operator-facing summary in chat (sheet link + import / categorise / match / unpaid counts and highlights). Do not invent amounts or invoices.

**Operator tone:** keep the final handback non-technical. Do **not** mention Apps Script or `.gs` files. Include unpaid counts / unpaid table highlights from step 4 in the final summary.

If `{workspace.local_path}/bookkeeping-test-session.yaml` is already `active`, leave it for the child skills; do not rewrite phases here.
