---
name: Reconcile Bank Statement Test
version: 1.3.2
description: >-
  Version 1.3.2. Use when the user wants Reconcile Bank Statement Test (sample /
  fixture bank reconcile). Runs bookkeeping-test Phase 1 (bank-statement.csv +
  recon inbox/sent EMLs), then Phase 2 (Cobalt / Lumen unpaid inbox + Northpeak
  sent), then Reconcile Bank Statement (Import → Categorise → Match → Find
  Unpaid Invoices). Prefer this over running phases and live skills separately.
---
# Reconcile Bank Statement Test

Orchestrator for the first test segment (includes unpaid fixtures). Read profile; load Drive / Sheets as the child steps require. Gmail is unused while the session is active — do not load or probe it.

**Milestones:** after Phase 1 staging, after Phase 2 staging, and at the final Report — flush action logs and post short chat progress per [`rules/action-recording/action-recording.md`](../../rules/action-recording/action-recording.md) **Milestones (progress + flush)** (labels e.g. `phase1_staged`, `phase2_staged`, `reconcile_test_report`). During step 3, Reconcile’s per-child milestones also apply.

## Steps

1. **Stage Phase 1** — follow [`bookkeeping-test.md`](bookkeeping-test.md) **Phase 1** fully (folders, copy `skills/bank-reconciliation/test-data/bank-statement.csv`, write session file). Milestone flush + short chat progress (`phase1_staged`). Do not stop for the operator after staging; continue.
2. **Stage Phase 2** — follow [`bookkeeping-test.md`](bookkeeping-test.md) **Phase 2** fully (append Cobalt unpaid + Lumen grace-pending to `inbox_emls`, and Northpeak DC-2403 to `sent_emls`). Milestone flush + short chat progress (`phase2_staged`). Continue without waiting for a separate unpaid prompt.
3. **Reconcile** — read and follow [`../bank-reconciliation/reconcile-bank-statement.md`](../bank-reconciliation/reconcile-bank-statement.md) (Import → Categorise → Match invoices → Find Unpaid Invoices). Child skills honour the active test session; Reconcile posts progress after each child skill.
4. **Report** — after staging and after reconcile (milestone flush first, then chat):
   - Share the **target reconciliation spreadsheet link** (never invent a Drive URL). If unavailable, tell the operator how to open it under Accounts / `2024` / `Y202411`.
   - Give plain-language “look here” bullets aligned with [`expected-results.md`](expected-results.md) § After Phase 1 **and** § After Phase 2 (e.g. Bank rows categorised; expense + revenue matches from fixtures; Summary Missing Expense for Staples, City Rides, and Metro Parking $15.00; Missing Revenue for Acme client payment; Expenses by Category pie; **Unpaid Expense**: Cobalt unpaid + Lumen pending; **Unpaid Revenue**: Northpeak unpaid; Gmail unused).
   - Note that those missing rows are intentional (no fixture email). **Metro Parking** has no sample PDF (guided demo practices **No Invoice Needed**). Sample PDFs for Staples / City Rides / Acme **manual chat attach** live under `skills/bank-reconciliation/test-data/manual-invoices/` on the public repo; the guided demo coaches sheet updates then download links after this step.
   - Point at those checklist sections for a fuller verify list.
   - If this run is **not** inside the guided demo, tell the operator the next paste is: `Run Update Bank Statement Test` (or continue the demo’s sheet-update / optional manual-attach steps first).

Do not invent amounts or invoices. Do **not** auto-match the manual-invoices PDFs (they are not in `inbox_emls` / `sent_emls`).
