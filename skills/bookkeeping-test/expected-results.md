# Bookkeeping test — expected results

Use after each **test bundle** (or after the live skills that follow a staged phase). Confirm Gmail was not searched or changed while a test session is active.

| Bundle | Checklist section |
| --- | --- |
| **Reconcile Bank Statement Test** | After Phase 1 **and** After Phase 2 (bundle stages both) |
| **Guided demo Step 1a** (Apply spreadsheet updates) | After Apply spreadsheet updates |
| **Find Unpaid Invoices Test** | After Phase 2 (standalone only) |
| **Update Bank Statement Test** | After Phase 3 |
| **Reconcile Bank Statement Test for December** | After Phase 4 |
| **Guided demo Step 3a** (December manual attach) | After optional December manual attach |

Fixed November month: **November 2024** (`202411`). Fixed today for Nov unpaid windows: **2024-11-25**.  
Fixed December month: **December 2024** (`202412`). Fixed today for Dec session: **2024-12-20**.

---

## After Phase 1 live skills (Bank / Match portion of Reconcile Bank Statement Test)

Reconcile Bank Statement Test also stages Phase 2 and runs Find Unpaid — use **After Phase 2** for unpaid table checks after that same bundle.

### Import

- [ ] Year / Extracts / `Y202411` (or profile month pattern) folders exist under Accounts
- [ ] Fixture `bank-statement.csv` is in Extracts for `202411`
- [ ] Month reconciliation Google Sheet exists (from versioned template; lookup tabs from prior month when present)
- [ ] Raw CSV data pasted under raw headers; reconciliation Date/Counterparty/Category/Credit/Debit left blank by Import

### Categorise

- [ ] One Bank row per CSV row; dates display as d-mmm
- [ ] SUM(Credit) / SUM(Debit) match the CSV totals
- [ ] Every Bank row has a non-empty **Category**
- [ ] `Categories` (with Type), `Counterparty-Match`, `Counterparties`, `Counterparty-Category` seeded consistently with Bank

### Match invoices

- [ ] Four expense matches from recon inbox EMLs (Acme, Northwind, Brightline, Harbor) with **Source = `Email`**, Invoice hyperlinks (filename labels), PDFs under `{drive.expenses_folder}`
- [ ] Two revenue matches from sent EMLs (Riverstone, Pixelforge) with **Source = `Email`**, PDFs under `{drive.revenue_folder}`
- [ ] Unmatched expense Debits remain for Staples + City Rides + Metro Parking (Invoice Required false / bank fee excluded from Missing; Personal Category alone does not exclude)
- [ ] Unmatched revenue Credit remains for Client Payment / Acme (no sent EML)
- [ ] Gmail was not used
- [ ] **Summary — Missing Expense Invoices** lists Staples + City Rides + Metro Parking ($15.00) as static agent-written rows (Invoice Required false / bank fee excluded)
- [ ] **Summary — Missing Expense Invoices** has No Invoice Needed + Personal Expense checkbox columns (passive marks; not written into by the agent; applied only via Apply spreadsheet updates — Personal sets Bank Category only as a one-time mark and does not amend Counterparty-Category unless the operator confirms always; No Invoice Needed writes Notes)
- [ ] **Summary — Missing Revenue Invoices** lists the unmatched credit as static agent-written rows (No Invoice Needed checkbox column present; passive; not written into)
- [ ] Exactly one blank row between each stacked Summary table (Missing Expense → Missing Revenue → Unpaid Expense → Unpaid Revenue); written rows did not overwrite lower titles or consume gap rows
- [ ] Summary table **data** cells are Arial 10 regular (not bold / not title-sized) with white / none background (not header blue)
- [ ] Summary table blocks are **kept** even when empty (title + headers); empty unpaid shells left intact
- [ ] Matching Bank rows highlighted light red; Invoice Required false / bank fee / Notes phrase not highlighted for missing invoices
- [ ] **Categories** includes Invoice Required (new categories default checked / true, including Personal*)
- [ ] **Expenses by Category** Totals are live `SUMIF`-style formulas; pie chart present/updated
- [ ] Operator handback lists remaining missing invoices and points to Summary

### After Apply spreadsheet updates (guided demo Step 1a)

Operator ticked **No Invoice Needed** for Metro Parking on Summary Missing Expense, changed Harbor Tools **Category** to **Office Supplies** on Bank Transactions, then ran Apply spreadsheet updates (`I have updated the spreadsheet`).

- [ ] Metro Parking Bank **Notes** contain `No invoice needed (operator)`
- [ ] Metro Parking is **not** listed on **Summary — Missing Expense Invoices**; light-red cleared on that Bank row
- [ ] Harbor Tools Bank **Category** is **Office Supplies**
- [ ] `Categories` includes **Office Supplies** (Type Expense) when seeded as new; counterparty mappings consistent
- [ ] Staples + City Rides still on Missing Expense; Acme credit still on Missing Revenue
- [ ] Gmail unused; Apply did not import CSV or search email

### After optional manual attach (guided demo Step 1b)

Operator downloaded the three PDFs from `skills/bank-reconciliation/test-data/manual-invoices/` on the public repo, dropped them into chat, and re-ran Match invoices (Manual path). Metro Parking is **not** in that attach set.

- [ ] Staples Debit matched with **Source = `Manual`**; Invoice filename-labeled under `{drive.expenses_folder}`
- [ ] City Rides Debit matched with **Source = `Manual`**; Invoice under Expenses
- [ ] Acme client Credit matched with **Source = `Manual`**; Invoice under `{drive.revenue_folder}` (DC-2404)
- [ ] **Summary — Missing Expense Invoices** no longer lists Staples or City Rides (clear data or empty under headers)
- [ ] Metro Parking stays off Missing Expense when Notes still contain `No invoice needed (operator)`
- [ ] **Summary — Missing Revenue Invoices** no longer lists the Acme client credit
- [ ] Light-red highlights cleared on those three Bank rows (Staples, City Rides, Acme)
- [ ] Gmail still unused; files were not taken from fixture inbox/sent EMLs

---

## After Phase 2 live skill (Find Unpaid — via Reconcile Bank Statement Test or Find Unpaid Invoices Test)

Session inbox includes recon expense EMLs **plus**:

- `skills/unpaid-invoices/test-data/emails/01-cobalt-mail.eml` (received 2024-11-18)
- `skills/unpaid-invoices/test-data/emails/02-lumen-analytics.eml` (received 2024-11-22)

Session sent includes recon revenue EMLs **plus**:

- `skills/unpaid-invoices/test-data/emails/sent/03-northpeak-dc-2403.eml` (sent 2024-11-08)

- [ ] Today treated as `2024-11-25`; `email_after` = `2024-10-01`; expense grace = 4 working days; revenue grace = 10 working days
- [ ] Config (by column-A label, not fixed `Bn`): **Today** = `2024-11-25`; **Expense Invoice grace period (working days)** = `4`; **Revenue Invoice grace period (working days)** = `10`
- [ ] Gmail was not used; transactions tab was **not** modified by unpaid skill
- [ ] Recon expense EMLs settle against existing Nov Debits (not listed as unpaid)
- [ ] Recon sent EMLs (Riverstone, Pixelforge) settle against existing Nov Credits (not listed as unpaid revenue)
- [ ] Cobalt Mail (`CM-4418`, `$88.00`) appears on **Unpaid Expense Invoices** as report **`unpaid`** (outside grace); sheet Status formula `unpaid`; Paid unchecked; no grace Note; **Date Paid** blank (not a `TODAY()` formula)
- [ ] Lumen Analytics (`LA-3301`, `$156.40`) appears as report **`pending`** (grace); **Note** = `Pending as invoice received less than 4 working days`; sheet Status formula `pending` (Config **Expense Invoice grace period (working days)**); Paid unchecked
- [ ] Northpeak Systems (`DC-2403`, `$1250.00`) appears on **Unpaid Revenue Invoices** as report **`unpaid`** (outside 10 working-day revenue grace); sheet Status `unpaid`; Reminder Sent unchecked; Date Reminder Sent blank; Invoice link under month Revenue when uploaded
- [ ] Unpaid Expense / Unpaid Revenue blocks kept (title/headers); Invoice links filename-labeled
- [ ] Unpaid data cells Arial 10 regular with white / none background; exactly one blank row between last Unpaid Expense data row and Unpaid Revenue title

---

## After Phase 3 live skills (Update Bank Statement Test)

Extracts contain the payment CSV (includes Cobalt Mail debit `-88.00` and Northpeak Systems credit `1250.00` on 2024-11-25). Lumen has **no** matching Debit.

### Import + Categorise

- [ ] Payment CSV pasted; Bank rows include Cobalt Mail debit and Northpeak Systems credit after categorise
- [ ] Reference tabs updated for any new counterparty/category

### Match invoices

- [ ] Match ran after Categorise (before Find Unpaid Invoices)
- [ ] Cobalt Mail Debit matched to its invoice when present in the fixture inbox / Expenses; Invoice link set on the Bank row
- [ ] Northpeak Systems Credit matched to DC-2403 when present in sent fixtures / Revenue; Invoice link set on the Bank row when matched
- [ ] Staples + City Rides (and unmatched Acme credit) remain missing where still unmatched; Summary refreshed with one-blank-row gaps and Arial 10 white-background data
- [ ] Metro Parking stays off Missing Expense when Bank Notes still contain `No invoice needed (operator)` (not re-flagged)

### Find Unpaid Invoices

- [ ] Cobalt invoice **settled** (dropped from Unpaid Expense Invoices) against the new Debit
- [ ] Northpeak invoice **settled** (dropped from Unpaid Revenue Invoices) against the new Credit
- [ ] Lumen Analytics (`LA-3301`, `$156.40`) **still pending** (grace, unmatched); Note still the expense grace text; sheet Status formula `pending` (Config **Expense Invoice grace period (working days)**)
- [ ] Gmail not used; Find Unpaid Invoices did not invent Bank rows (Import/Categorise/Match added or updated them)
- [ ] Unpaid Expense block kept with the Lumen row still present; Unpaid Revenue block kept (empty shell or no Northpeak row); Arial 10 white-background data; one blank row before Unpaid Revenue

---

## After Phase 4 live skills (Reconcile Bank Statement Test for December)

Session uses `statement_month: "202412"`, `today: "2024-12-20"`. Extracts contain `skills/bank-reconciliation/test-data/202412/bank-statement.csv`. Inbox includes December recon EMLs plus Cobalt + Lumen unpaid EMLs; sent includes December revenue EMLs plus Northpeak.

### Import

- [ ] Year / Extracts / `Y202412` folders exist under Accounts
- [ ] Fixture December `bank-statement.csv` is in Extracts for `202412`
- [ ] **New** month reconciliation Google Sheet exists (from versioned template)
- [ ] Lookup tabs (`Categories`, `Counterparties`, `Counterparty-Match`, `Counterparty-Category`, `Email matching`) have data rows copied from the November sheet when present (not empty template-only for repeating merchants)
- [ ] Open November **Unpaid Expense / Unpaid Revenue** data rows were **seeded** onto December Summary unpaid tables when present (e.g. Lumen Analytics may appear on Dec Unpaid right after Import, before Find Unpaid settles it)
- [ ] Bank / Missing lists / Expenses by Category / Config were **not** copied wholesale from November
- [ ] Raw CSV data pasted under raw headers; reconciliation Date/Counterparty/Category/Credit/Debit left blank by Import

### Categorise

- [ ] One Bank row per CSV row; dates display as d-mmm
- [ ] SUM(Credit) / SUM(Debit) match the December CSV totals
- [ ] Every Bank row has a non-empty **Category**
- [ ] Repeating merchants (Acme, Northwind, Brightline, Harbor, Cobalt, Riverstone, Pixelforge, Bank fee, Lumen) reuse November mappings where keys already exist; Orbit Supplies + Cascade Couriers get new mapping rows as needed
- [ ] Bank includes **Lumen Analytics** Debit **−$156.40** (description / merchant references `LA-3301`)

### Match invoices

- [ ] Five expense matches from Dec recon inbox EMLs (Acme, Northwind, Brightline, Harbor, Cobalt) with **Source = `Email`**, Invoice hyperlinks under `{drive.expenses_folder}`
- [ ] Two revenue matches from Dec sent EMLs (Riverstone `DC-2405`, Pixelforge `DC-2406`) with **Source = `Email`**, PDFs under `{drive.revenue_folder}`
- [ ] Unmatched expense Debits remain for **Orbit Supplies** + **Cascade Couriers** (bank fee / Invoice Required false excluded from Missing)
- [ ] Lumen Debit may already have an Invoice link if Match found the Nov Expenses PDF and moved it into Dec Expenses (prior-month folder check); otherwise Find Unpaid completes the link in the next section
- [ ] Gmail was not used
- [ ] **Summary — Missing Expense Invoices** lists Orbit Supplies ($52.40) + Cascade Couriers ($22.80) as static agent-written rows (Lumen is **not** missing — it is a prior unpaid settlement, not a Dec Match expense EML)
- [ ] Summary table gaps / Arial 10 white data / empty shells kept as in Phase 1 rules

### Find Unpaid Invoices

- [ ] Config **Today** = `2024-12-20` (label-based); Gmail unused
- [ ] Lumen Analytics (`LA-3301`, `$156.40`) **settled** against the December Debit: **not** listed on Dec **Unpaid Expense Invoices**
- [ ] November Summary **Unpaid Expense Invoices** **no longer** lists Lumen (prior unpaid row cleared)
- [ ] Invoice PDF for `LA-3301` is under **December** `{drive.expenses_folder}` (moved from November Expenses when it lived there); no duplicate left only in November
- [ ] December Bank Lumen Debit has an **Invoice** filename-labeled hyperlink to that PDF; **Ref** = `LA-3301` when known

### After optional December manual attach (guided demo Step 3a)

Operator downloaded Orbit + Cascade PDFs from `skills/bank-reconciliation/test-data/manual-invoices/`, dropped them into chat, and re-ran Match invoices (Manual path) on the December sheet.

- [ ] Orbit Supplies Debit matched with **Source = `Manual`**; Invoice filename-labeled under `{drive.expenses_folder}`
- [ ] Cascade Couriers Debit matched with **Source = `Manual`**; Invoice under Expenses
- [ ] **Summary — Missing Expense Invoices** no longer lists Orbit or Cascade
- [ ] Light-red highlights cleared on those two Bank rows
- [ ] Gmail still unused; files were not taken from fixture inbox/sent EMLs
