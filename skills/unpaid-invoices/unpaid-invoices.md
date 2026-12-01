---
name: Find Unpaid Invoices
version: 1.7.1
description: >-
  Version 1.7.1. Use when the user wants to Find Unpaid Invoices — find unpaid
  expense invoices in their inbox and unpaid revenue invoices in Sent, list
  invoices not yet settled by bank Debit/Credit on the current or previous month
  sheets, refresh Summary Unpaid Expense Invoices and Unpaid Revenue Invoices,
  or check pending payments awaiting the bank statement. Reads prior-month
  Summary unpaid rows (Import may also seed them onto a new month Summary);
  when a payment matches on another month’s Bank, clears that prior unpaid row,
  moves the invoice PDF into the payment month’s Expenses/Revenue folder, and
  links Invoice on the matching Bank row. Ensures Config (Today, Expense Invoice
  grace period, Revenue Invoice grace period). Expense Status: Status `paid`
  when checkbox true, else grace pending, else unpaid; ticking Paid clears Note.
  Revenue Status via Reminder Sent then grace pending then unpaid. Paid /
  Reminder Sent stamp Date Paid / Date Reminder Sent as static dates via the
  sheet’s bound Apps Script (copied with the template) — never TODAY() formulas.
  Do not inspect or install Apps Script at runtime. Formats unpaid data as Arial
  10 with white / none background and keeps one blank row between Unpaid Expense
  and Unpaid Revenue. Requires Import bank CSV and Categorise bank data (and
  usually Match invoices / Reconcile Bank Statement) for the months being read.
  Never deletes Summary table blocks when empty — keeps title/headers and clears
  data only. If `{workspace.local_path}/bookkeeping-test-session.yaml` is active,
  use that session’s today and fixture inbox/sent EMLs instead of Gmail.
---
# Find Unpaid Invoices

Find invoices **received** (expense / inbox) and **sent** (revenue / Sent) that are not yet settled by a matching bank Debit or Credit on the current or previous month’s reconciliation workbook. Write the Summary **Unpaid Expense Invoices** and **Unpaid Revenue Invoices** tables on the **target** (most recent) workbook (keep each block even when empty). Also read prior-month Summary unpaid rows: when they settle against a payment-month Bank Debit/Credit, clear them from the prior Summary, **move** the PDF into that payment month’s Expenses/Revenue folder, and set the Bank **Invoice** link. This skill depends on **Import** + **Categorise** having already been run for the months being read — it does **not** import CSVs or create month sheets. Import may **seed** prior unpaid onto a new month Summary for early visibility; this skill remains authoritative for merge, settlement, Status rewrite, prior-month clear, and PDF relocate (Import’s “do not modify previous month” rule does not apply to those settlement clears).

**Config (skill-local):**

| Key | Default | Meaning |
| --- | --- | --- |
| `grace_working_days_expense` | `4` | Working days (Mon–Fri only; no holiday calendar) after the **email received** date for expense grace (`pending` Status / Note / chat) |
| `grace_working_days_revenue` | `10` | Working days after the **email sent** date for revenue grace (`pending` Status / Note / chat unless Reminder Sent) |

Substitute `{grace_working_days_expense}` / `{grace_working_days_revenue}` everywhere below with those configured integers. If the operator later changes the defaults in this file, use the new values for report classification and the spreadsheet **Config** tab.

**Spreadsheet Config tab** (target workbook) — locate rows by **label in column A**, value in column B (row numbers may change, e.g. a **Version** row above Today):

| Label (column A) | Value (column B) |
| --- | --- |
| Today | Run/session today (real date value with number format `d-mmm` e.g. 10-Nov, not a formula, when a test session fixes today; otherwise `=TODAY()` or the run date, still displayed `d-mmm`) |
| Expense Invoice grace period (working days) | `{grace_working_days_expense}` |
| Revenue Invoice grace period (working days) | `{grace_working_days_revenue}` |

On every unpaid run against the target workbook: ensure a sheet named **Config** exists with those labels; **find each label in column A** and write the matching value in column B (do **not** assume `B1`/`B2`/`B3`). Status formulas and Apps Script must also resolve Config by label. If an older sheet still has label **Invoice grace period (working days)**, rename it to **Expense Invoice grace period (working days)** and ensure the Revenue grace label/row exists.

Read [`config/profile.yaml`](../../config/profile.yaml) for `{google_account}`, `{company.name}`, `{drive.*}`, `{workspace.local_path}`. Load the Google Drive and Google Sheets connectors (and their skills) before Drive / Sheets work. When a test session is active, skip Gmail entirely (use fixtures). For **live** inbox/Sent search: before the first Gmail call, load and probe the Gmail connector for `{google_account}`; if it fails, explain how to grant access in plain language and **stop that email path** (do not invent unpaid rows from mail). Drive / Sheets work already done in the same run can remain. Never invent amounts, refs, or Drive links. Never send, reply to, or change any emails.

Do this Drive work under the same Accounts tree as bank reconciliation. If you must save a PDF or scratch file **locally**, write it under `{workspace.local_path}/`. Create that folder if needed.

## Test session (optional)

At the start, check `{workspace.local_path}/bookkeeping-test-session.yaml`. If it exists and `active` is true:

- Use `today` from the session (fixture default `2024-11-25`) instead of the real calendar date.
- Derive `email_after` and current/previous months from that today.
- For inbox search, open each path/glob in `inbox_emls` — **never** search or change Gmail.
- For Sent / revenue search, open each path/glob in `sent_emls` — **never** search Gmail Sent.
- When `company_addressee_override` is set (e.g. **Demo Company Ltd**), use it for addressee checks instead of flagging a mismatch vs `{company.name}` alone.
- Do **not** import a payment CSV or invent/append bank Debits/Credits — Import / Categorise own creating Bank rows (after Test Phase 3, the operator re-runs those skills first). This skill **may** set **Invoice** / **Ref** on an existing Bank row when settling a cross-month unpaid payment (section 5b), and may clear settled rows from a prior-month unpaid Summary.
- When extracting a PDF from an EML before Drive upload, stage under `{workspace.local_path}/`.
- Write that fixed today into the Config row labeled **Today** (column B; static date, number format `d-mmm`) so Status grace formulas and Apps Script stamps match the fixture.

Session setup is owned by [`skills/bookkeeping-test/bookkeeping-test.md`](../bookkeeping-test/bookkeeping-test.md).

## Prerequisites

1. Quick start (or Customizable) is verified; profile is present.
2. At least one of **current calendar month** or **previous calendar month** reconciliation sheets exists on Drive (named from `{drive.sheet_title_pattern}`), with categorised Debit/Credit rows. If **neither** exists, **stop** and tell the operator to run Import bank CSV and Categorise bank data first. When a test session is active, that means the Nov 2024 sheet from those skills after Test Phase 1 (and after Phase 3 re-import when settling Cobalt / Northpeak).
3. Scope is **expense (inbox) and revenue (Sent)**. Fill both unpaid Summary blocks as described below.

## 1. Resolve months, sheets, and email window

- **Today** = the run date in the operator’s locale (calendar date), unless a test session sets `today`.
- **Current month** = calendar month of today; **previous month** = the month before that (year rolls for January).
- **Email search start (`email_after`):** first calendar day of the **previous** month. Example: today 23 Nov → search mail after `YYYY/10/01` (Gmail `after:YYYY/M/D` with no leading zeros required). With session today `2024-11-25`, `email_after` = `2024-10-01`.
- **Locate recon sheets** the same way as bank reconciliation:
  - Year folder `{drive.year_folder_pattern}` under `{drive.root_path}` / `{drive.root_path}/{drive.accounts_folder}` (use whichever layout the profile and existing Drive tree use — match live folders; do not invent a second Accounts segment if `root_path` is already `/Accounts`).
  - Month folder `{drive.month_folder_pattern}` (`{YYYYMM}` = that statement month).
  - File `{drive.sheet_title_pattern}` (`{company_name}` = `{company.name}`).
- Open **current** and **previous** month sheets when present. If only one exists, continue with that one and note the missing month in the final report.
- **Target workbook** for Summary writes and Expenses / Revenue uploads: the **most recent available** month sheet (prefer current month when it exists).
- Ensure `{drive.expenses_folder}` and `{drive.revenue_folder}` exist **inside that spreadsheet’s month folder** (create once if missing).
- Ensure the target workbook has a **Config** tab and write today / expense grace / revenue grace into the **value cells beside those labels** (see Config table above) before Status formulas are written.
- Assume the workbook’s bound Apps Script (Paid / Reminder Sent date stamps) came with the template Drive copy — do **not** inspect, install, or replace it.

## 2. Read existing Unpaid Expense and Unpaid Revenue rows (if any)

### 2a. Target workbook

On the target workbook’s **Summary** tab, locate each block by **title / header text**, not fixed coordinates.

**Unpaid Expense Invoices** expected headers: **Date | Counterparty | Amount | Ref | Invoice | Paid | Date Paid | Status | Note**.

**Unpaid Revenue Invoices** expected headers: **Date | Counterparty | Amount | Ref | Invoice | Reminder Sent | Date Reminder Sent | Status | Note**.

If a block exists, read every data row under the headers into memory (all columns). Tag each row `source: target_summary`. Treat **Paid** / **Reminder Sent** as true when the cell is boolean `TRUE`, checkbox checked, or a clear truthy value. Preserve these for merge (section 6). If a block is absent, start with an empty existing set for that side.

### 2b. Previous-month workbook (when present)

If a previous-month reconciliation sheet exists, read its **Summary** Unpaid Expense and Unpaid Revenue blocks the same way (title/headers, all columns). Tag each row `source: prior_summary` and remember which month workbook it came from. These rows are settlement candidates even when the target Summary looks empty. Import may already have **seeded** the same open unpaid rows onto a new month’s Summary (see [`import-bank-csv.md`](../bank-reconciliation/import-bank-csv.md)); still read the prior sheet so settlement can clear it and relocate PDFs.

Merge later by identity **Ref + Counterparty + Amount**: prefer **target** operator fields (Paid / Reminder Sent / Note / Invoice link) when both sheets have the same invoice; otherwise keep the prior row’s fields and Invoice link. After settlement, rewrite the target unpaid tables (§8) so settled seeded rows do not remain.

## 3. Search inbox for expense invoices

**If a test session is active**, open each EML from `inbox_emls` instead of searching Gmail — do not use `{google_account}` Gmail.

**Otherwise (live):** on `{google_account}`, search **inbox only** (not Sent, not Trash) for messages on or after `email_after` that look like payable invoices:

- Subject / body cues: `invoice`, `tax invoice`; treat `receipt` as an invoice only when it is clearly a payable vendor bill.
- Prefer messages with PDF attachments.
- Optionally boost with sender addresses / domains from the target sheet’s `Email matching` tab when that tab has rows.

For each candidate message:

1. Prefer a **PDF attachment**. If the invoice is only in the body or behind a link, download or render under `{workspace.local_path}/` and note that in chat (and later in **Note** only if the operator would need to know).
2. Extract **Counterparty** (vendor), **Amount** (total due), **Ref** (invoice number when present), **received date** (message date), and invoice/document date when present (for the Date column and filename; fall back to received date).
3. When the addressee is checkable and is clearly not `{company.name}` (or not `company_addressee_override` when a test session sets it), flag in chat; still list the row if it is clearly payable to the company.
4. **Never invent** Amount or Ref — leave Ref blank when unknown; skip the message if Amount cannot be determined.
5. Deduplicate by **Ref + Counterparty + Amount** (when Ref is blank, use Counterparty + Amount + received date). Keep one record per invoice.

## 3b. Search Sent for revenue invoices

**If a test session is active**, open each EML from `sent_emls` instead of searching Gmail Sent.

**Otherwise (live):** on `{google_account}`, search **Sent** only for outbound invoices on or after `email_after`:

- Subject / body cues: `invoice`, `tax invoice`.
- Prefer messages with PDF attachments.
- Sender is typically `{company.name}` / billing for the company; the **Counterparty** is the **client** (To: / bill-to), not `{company.name}`.

For each candidate message:

1. Prefer a **PDF attachment**; stage under `{workspace.local_path}/` when extracting.
2. Extract **Counterparty** (client), **Amount**, **Ref**, **sent date** (message date), and invoice/document date when present (Date column / filename; fall back to sent date).
3. **Never invent** Amount or Ref — leave Ref blank when unknown; skip if Amount cannot be determined.
4. Deduplicate by **Ref + Counterparty + Amount** (same rules as expenses).

Recon sent fixtures that already match Credits on the statement will settle in section 5 and must **not** remain on Unpaid Revenue.

## 4. Read bank Debits and Credits from both months

For each available recon sheet, resolve the transactions tab like bank reconciliation: start from `{drive.sheet_tab}`; if missing, find the tab with Date / Counterparty / Debit / Credit / Invoice (may be `Bank Transactions` or `Bank`). Locate the header row by **column names**.

Collect every row with **Debit > 0**: Date, Counterparty, Debit, Ref, Invoice (and Category when present), plus which **month workbook** the row lives on.

Collect every row with **Credit > 0**: Date, Counterparty, Credit, Ref, Invoice (and Category when present), plus which **month workbook** the row lives on.

Treat a row as a **bank fee** when Category or Counterparty matches `bank fee` or `service fee` (case-insensitive). Bank-fee Debits are **not** payment evidence for vendor invoices.

## 5. Match invoices to bank rows

Candidates for settlement include: inbox discoveries (section 3), Sent discoveries (section 3b), **target** unpaid rows (section 2a), and **prior-month** unpaid rows (section 2b).

An expense invoice is **settled** when a non–bank-fee Debit matches:

- **Amount** equals Debit (allow only trivial rounding; if FX makes equality unclear, prefer Ref / Counterparty confirmation and note uncertainty in chat — do not force a weak match), and
- **Counterparty** loose match (contains / key words / `Counterparty-Match` / `Email matching` sender domain), and/or
- **Ref** equals the sheet **Ref** when both are present (or Ref appears in the bank Description / merchant text when Bank Ref is blank).

A revenue invoice is **settled** when a Credit matches with the same amount / counterparty / Ref rules (Credit instead of Debit).

For each settled invoice, **record** the matching Bank row (which month workbook + row identity: Date / Counterparty / Debit or Credit / Ref). Settled invoices are **removed** from unpaid tables (do not keep them as `pending`) — see section 5b for cross-month PDF move and prior Summary clear.

### 5b. Cross-month settlement (prior Summary → payment month)

When an invoice is settled and the matching Bank Debit/Credit is on a **different** month workbook than the unpaid Summary row that held it (typical: unpaid on **previous** Summary, payment on **current**/target Bank):

1. **Resolve the invoice PDF.** Prefer the unpaid row’s **Invoice** hyperlink; else search the prior month `{drive.expenses_folder}` / `{drive.revenue_folder}` for `YYYYMMDD_Counterparty_Ref.pdf` or a file matching Ref / Counterparty / Amount; else use the PDF from the email discovery for that invoice.
2. **Move** (do not copy) that file into the **payment month** folder — the month folder of the workbook that holds the matching Bank row — under `{drive.expenses_folder}` (expense) or `{drive.revenue_folder}` (revenue). Create the destination folder if missing. Keep `YYYYMMDD_Counterparty_Ref.pdf` naming; rename only to avoid collisions. Do **not** leave a duplicate in the prior folder.
3. **Update the matching Bank row:** set **Invoice** to a filename-labeled hyperlink to the new Drive location (**Clip** overflow). Set **Ref** from the invoice when Bank Ref is empty. Do not invent amounts. Leave **Source** unchanged unless it is empty and this skill filed the PDF this run — then `Drive` is acceptable; do not overwrite an existing Source.
4. **Clear the prior Summary unpaid row:** on the previous-month Summary, remove that invoice’s data row(s) from Unpaid Expense or Unpaid Revenue. **Keep** title and headers (empty shell when no unpaid rows remain). Preserve exactly one blank row between Unpaid Expense and Unpaid Revenue on that sheet. Set remaining unpaid **data** cells (if any) to Arial 10 regular with white / none background. Do **not** rewrite Missing Expense/Revenue or Expenses by Category on the prior sheet (Match owns those).

Same-month settlement (payment Bank row and unpaid Summary on the same workbook) keeps today’s drop-from-unpaid behavior: do not move a PDF that is already in that month’s Expenses/Revenue folder unless it still needs uploading from email/Unfiled.

## 6. Merge candidates and classify for the report

### Expenses

Build the expense candidate set:

- All invoices found in section 3, **plus**
- Existing Unpaid Expense Summary rows from the **target** workbook (section 2a) that are still relevant: still in the email window, or **Paid** is true (awaiting bank), even if older than the window, **plus**
- Unpaid Expense rows from the **previous-month** Summary (section 2b) that are still unsettled (include even if older than the email window — prior Summary is authoritative for open unpaid).

Identity key: **Ref + Counterparty + Amount**. When merging, **preserve** operator fields: **Paid** (checkbox), **Date Paid** (static date when present), **Note**, and an existing **Invoice** Drive link (prefer target over prior when both exist). Do **not** preserve static **Status** — Status is always rewritten as a formula in section 8. Do **not** overwrite a non-empty **Date Paid** with a formula.

**Expense grace Note text** (exact):

`Pending as invoice received less than {grace_working_days_expense} working days`

**Expense report classification** (apply in order):

1. Bank Debit match (section 5) → **drop** the row (settled).
2. Else if **Paid** is true → report as **`paid`** (awaiting bank Debit). Clear **Note** (no grace Note while Paid).
3. Else if the **email received** date is within the last `{grace_working_days_expense}` **working days** (Mon–Fri only, counting backward from today) → report as **pending** (grace) and set **Note** to the expense grace Note text.
4. Else → report as **unpaid**. Clear the grace Note text from **Note** if it was previously set for this row (leave other operator Notes alone).

**Expense sheet Status** is owned by formula (section 8): **`paid`** when the Paid checkbox is true; else `pending` when still inside Config expense grace; else `unpaid`.

### Revenue

Build the revenue candidate set:

- All invoices found in section 3b, **plus**
- Existing Unpaid Revenue Summary rows from the **target** workbook that are still relevant: still in the email window, or **Reminder Sent** is true, even if older than the window, **plus**
- Unpaid Revenue rows from the **previous-month** Summary (section 2b) that are still unsettled (include even if older than the email window).

Preserve: **Reminder Sent**, **Date Reminder Sent** (static), **Note**, **Invoice** link (prefer target over prior when both exist). Do **not** preserve static **Status**.

**Revenue grace Note text** (exact):

`Pending as invoice sent less than {grace_working_days_revenue} working days`

**Revenue report classification** (apply in order):

1. Bank Credit match (section 5) → **drop** the row (settled).
2. Else if **Reminder Sent** is true → report as **Reminder Sent**.
3. Else if the **email sent** date is within the last `{grace_working_days_revenue}` **working days** → report as **pending** (grace) and set **Note** to the revenue grace Note text.
4. Else → report as **unpaid**. Clear the revenue grace Note text if it was previously set for this row.

**Revenue sheet Status** formula (section 8): Reminder Sent → `Reminder Sent`; else within Config revenue grace → `pending`; else `unpaid`.

### Paid / Reminder Sent checkbox workflow (operator)

**Expense — Paid**

1. During grace, Status already shows `pending` (and Note carries the grace text) even if Paid is unchecked. Outside grace with Paid unchecked, Status shows `unpaid`.
2. Operator pays the vendor, then ticks **Paid**.
3. Apps Script sets **Date Paid** (static from Config Today / sheet today) and **clears Note**. Status becomes **`paid`** via formula. The row stays until a matching Debit appears; then the skill drops the row on a later run.

**Revenue — Reminder Sent**

1. During grace, Status shows `pending`. Outside grace with Reminder Sent unchecked, Status shows `unpaid`.
2. Operator sends a reminder, then ticks **Reminder Sent**.
3. Apps Script sets **Date Reminder Sent** from the Config **Today** value (static). Status becomes `Reminder Sent` via formula. The row stays until a matching Credit appears; then the skill drops the row on a later run.

Preserve operator **Note** on re-runs unless cleared, except: always set or clear the grace Note text per classification above.

## 7. Ensure Expenses / Revenue PDF and Invoice link

For every **expense** row that remains after section 6:

- If the row already has a valid **Invoice** hyperlink from a prior unpaid run, **reuse** it (do not re-upload).
- Else if a Bank Transactions Debit already has this invoice filed (same Ref / Counterparty / Amount) but the unpaid row is not yet settled by match rules, prefer that Drive file / link.
- Else upload the PDF to the target month `{drive.expenses_folder}` as `YYYYMMDD_Counterparty_Ref.pdf` (`YYYYMMDD` from invoice/document date, else email received date; `Ref` = invoice reference; no duplicates).
- Set **Invoice** to a Sheets hyperlink whose **visible label is the saved filename** (not the raw URL). Format Invoice with **Clip** text overflow — not Wrap.

For every **revenue** row that remains after section 6: same rules, but upload / reuse under `{drive.revenue_folder}` and prefer an existing Credit-row Invoice link when present.

## 8. Write the Summary blocks

Write unpaid tables on the **target** workbook only (after section 5b has already cleared settled rows from the prior Summary when needed). Settled invoices — including those cleared from prior Summary — must **not** appear on the target rewrite.

**Keep blocks; clear data when empty** (same pattern as match-invoices Summary): **never delete** an unpaid block because it has no rows. Always **keep** the title and headers. If it has **at least one** row after section 6, fill the table. If it has **no** rows, **clear** data under the headers so only the titled empty table remains.

Locate blocks by header text. Do **not** redesign title/header colours. **Do** set unpaid **data** cells to **Arial 10 regular** (not bold) with **white / none** background after every write. Do **not** touch **Missing Expense Invoices**, **Missing Revenue Invoices**, or **Expenses by Category** ([`match-invoices.md`](../bank-reconciliation/match-invoices.md) owns those).

**Do not write helper / legend text** on unpaid title rows. Grace explanation belongs only in **Note** for grace rows. On each run, **clear** any leftover helper/legend cells on the title rows.

### Unpaid Expense Invoices — if at least one row

1. Keep or create title and headers: **Date | Counterparty | Amount | Ref | Invoice | Paid | Date Paid | Status | Note**.
2. **Insert sheet rows before writing data.** Count **N** expense rows. Under the Unpaid Expense header there must be room for **N** data rows **plus exactly one blank gap row** before **Unpaid Revenue Invoices**. Insert if needed. **Never** overwrite another block or the gap row.
3. Clear previous data rows under the headers, then write rows for this run.
4. **Paid** cells must be checkboxes (boolean). Leave Paid unchecked (`FALSE`) for new rows unless preserved.
5. **Date** as a real date with number format **`d-mmm`** (e.g. 10-Nov, same as Bank Transactions); **Amount** as a number. **Note:** when Paid is true, **clear Note**. Else grace-pending expense rows get the expense grace Note text; otherwise preserve operator Note / clear stale grace text.
6. **Date Paid:** write a **static date** with number format **`d-mmm`** when Paid is true and Date Paid is already set (preserve). When Paid is true and Date Paid is empty, write the Config **Today** value (or run today) as a static date with **`d-mmm`** (**safety backstop**). When Paid is false, leave Date Paid blank. **Never** write `=IF(Paid,TODAY(),"")` or any Date Paid formula.
7. **Status** — formula only (locate Summary columns by header; resolve Config by **label**, not a fixed `B1`/`B2`). Paid wins over grace. Prefer the absolute `Config!$B$n` cell found beside each label at write time (same approach as `unpaid-checkbox-dates.gs`); equivalent INDEX/MATCH by label is fine:

```text
Status: =IF(PaidCell,"paid",IF(NETWORKDAYS(DateCell,IF(OR(TodayCell="",TodayCell=0),TODAY(),TodayCell))-1<ExpenseGraceCell,"pending","unpaid"))
```

`TodayCell` / `ExpenseGraceCell` are the `Config!$B$n` cells found beside labels **Today** and **Expense Invoice grace period (working days)**. If Today is blank or 0, grace uses `TODAY()`.

8. After writing, set every Unpaid Expense **data** cell to **Arial 10 regular**, background **white / none**. Re-read and confirm **exactly one blank row** before the Unpaid Revenue title.

### Unpaid Expense — zero rows

**Keep** title and headers; **clear** data and title-row helpers; keep **exactly one blank row** before Unpaid Revenue.

### Unpaid Revenue Invoices — if at least one row

1. Keep or create title and headers: **Date | Counterparty | Amount | Ref | Invoice | Reminder Sent | Date Reminder Sent | Status | Note**. Prefer the template location; create only if missing entirely. If an older sheet has revenue headers without Reminder Sent / Date Reminder Sent, insert those columns before Status (do not leave Status immediately after Invoice).
2. Insert sheet rows under the Unpaid Revenue header for **Nr** data rows as needed (no required block below; still do not spill into unrelated content).
3. Clear previous data; write this run’s rows.
4. **Reminder Sent** cells must be checkboxes. Unchecked for new rows unless preserved.
5. **Date** as a real date with number format **`d-mmm`**. **Date Reminder Sent:** static date with **`d-mmm`** when Reminder Sent is true (preserve existing; backstop with Config **Today** / run today if empty). Blank when Reminder Sent is false. **Never** a formula.
6. **Note:** revenue grace-pending rows get the revenue grace Note text; otherwise preserve / clear stale grace text.
7. **Status** — formula only (Config by label, same as expense):

```text
Status: =IF(ReminderSentCell,"Reminder Sent",IF(NETWORKDAYS(DateCell,IF(OR(TodayCell="",TodayCell=0),TODAY(),TodayCell))-1<RevenueGraceCell,"pending","unpaid"))
```

`RevenueGraceCell` is the Config value beside **Revenue Invoice grace period (working days)**. Example if Date is A, Reminder Sent is F, Status is H, row 40, and Config Today / revenue grace resolve to `$B$2` / `$B$4`:  
`=IF(F40,"Reminder Sent",IF(NETWORKDAYS(A40,IF(OR(Config!$B$2="",Config!$B$2=0),TODAY(),Config!$B$2))-1<Config!$B$4,"pending","unpaid"))`

8. Arial 10 regular, white / none on data cells.

### Unpaid Revenue — zero rows

**Keep** title and headers; **clear** data under the headers. Do **not** delete the block.

Match invoices owns Missing / Expenses-by-Category Summary updates; **this skill owns** both unpaid blocks’ data (fill or clear under existing headers).

## 9. Report (chat)

**Nested** (invoked by Reconcile / a test orchestrator that continues): skip chat Report; optional `unpaid_complete` milestone to local JSONL only; continue to the parent’s final handback.

**Standalone** (this skill is the top-level request): flush the Logs Sheet once per [`rules/action-recording/action-recording.md`](../../rules/action-recording/action-recording.md) (JSONL already written live), then post the report in chat.

Include:

- Target sheet link and which month sheets were read; note any missing month.
- Email window (`email_after` → today); expense grace `{grace_working_days_expense}` and revenue grace `{grace_working_days_revenue}`; confirm Config **Today** / expense grace / revenue grace labels were set.
- Expense counts: **settled**, **pending** (grace), **`paid`** (checkbox, awaiting bank), **unpaid**.
- Revenue counts: **settled**, **pending** (grace), **Reminder Sent**, **unpaid**.
- **Cross-month settlements** (if any): Counterparty, Amount, Ref; which prior month unpaid row was cleared; payment-month Bank row; that the PDF was moved into that month’s Expenses/Revenue and Invoice was linked on Bank.
- Lists for unpaid vs pending / paid / Reminder Sent: Date, Counterparty, Amount, Ref, Paid or Reminder Sent, and sheet Status / date columns (formula results / static dates).
- In plain language: after paying a vendor, tick **Paid**; after chasing a client, tick **Reminder Sent**. Rows drop when the matching bank line appears and this skill is re-run (including when the payment lands next month — prior unpaid is cleared and the invoice file moves to that month). Keep the handback non-technical — do **not** mention Apps Script or `.gs` files.
- Month `{drive.expenses_folder}` / `{drive.revenue_folder}` links and filename-labeled Invoice links.
- When a test session is active, confirm Gmail was not used. Note that this skill may update Bank **Invoice** / **Ref** on settled payment rows and may clear prior-month unpaid Summary rows; it still does not import CSV or invent Bank Debit/Credit rows.
