---
name: Import bank CSV
version: 1.3.0
description: >-
  Version 1.3.0. Use when the user wants to import or paste the latest bank
  statement CSV into their Google Sheets reconciliation workbook: prepare the
  month Drive folders, create each new month sheet by Drive-copying the
  version-matched shared template (`{templates.reconciliation_sheet_version}` /
  `{templates.reconciliation_version_folder_id}`), overlay lookup tabs and open
  Summary unpaid expense/revenue rows from the prior month when present, and
  paste the CSV into the raw import columns only. Does not fill Date,
  Counterparty, Category, Credit, Debit, or Invoice columns — run Categorise
  bank data next (or the one-shot Reconcile Bank Statement wrapper). If
  `{workspace.local_path}/bookkeeping-test-session.yaml` is active, use that
  session’s statement month and the CSV already staged in Extracts.
---
# Import bank CSV

Do this Drive work under `{drive.root_path}/{drive.accounts_folder}`. Use the Google Drive and Google Sheets connectors (load the google-drive and google-sheets skills first). Read [`config/product.yaml`](../../config/product.yaml) for `{templates.*}` (and `{docs.*}` / `{github.*}` when needed).

If you must save a CSV or other file **locally** before uploading to Drive (or as a scratch copy), write it under `{workspace.local_path}/` (see `rules/tutorial-workspace.md`). Create that folder if needed. Do not leave tutorial temps in the repo root or under `skills/`.

**New-month workbook template:** every new month uses the shared Google Sheet for `{templates.reconciliation_sheet_version}` from Drive folder `{templates.reconciliation_version_folder_id}` (Sheet pin `{templates.reconciliation_sheet_id}` / `{templates.reconciliation_sheet_url}` in `config/product.yaml`). **Drive `copy_file`** that Sheet into the month folder and rename to `{drive.sheet_title_pattern}`; then copy lookup-tab **data** and open **Unpaid Expense / Unpaid Revenue** Summary data rows from the previous month when it exists. Never edit the source template; only the month copy. Do **not** copy the entire previous month workbook. The Drive copy includes the template’s bound Apps Script (Paid / Reminder Sent date stamps) — do **not** inspect, install, or replace Apps Script at runtime.

**Next skill:** after a successful import, tell the operator to run [`categorise-bank.md`](categorise-bank.md). For Import → Categorise → Match in one go, use [`reconcile-bank-statement.md`](reconcile-bank-statement.md).

## Test session (optional)

At the start of the run, check for `{workspace.local_path}/bookkeeping-test-session.yaml`. If it exists and `active` is true:

- Use `statement_year` / `statement_month` from the session (fixture default: `2024` / `202411`) instead of guessing “last month.”
- Prefer the bank CSV already staged in that month’s Extracts folder by [`skills/bookkeeping-test/bookkeeping-test.md`](../bookkeeping-test/bookkeeping-test.md). Do not invent another CSV or re-copy fixtures yourself.
- Sheet titles still use `{company.name}` from the profile.

If no active session file, resolve the statement month from the operator (or last calendar month) as usual.

## 1. Prepare the month's folder and sheet

- **Year and month folders.** The year folder is `{drive.year_folder_pattern}` under `{drive.root_path}/{drive.accounts_folder}` (`{YYYY}` is the year of the month being reconciled). If that year folder does not exist, create it, and create its `{drive.extracts_folder}` subfolder. Then create the month folder `{drive.month_folder_pattern}` inside the year folder if it does not exist (`{YYYYMM}` is the statement month).
- **CSV.** Look first for the bank CSV in `{drive.root_path}/{drive.accounts_folder}/{drive.year_folder_pattern}/{drive.extracts_folder}/{drive.month_folder_pattern}/`. If it is not there, ask the user for it. When the user provides it, save it into that Drive folder, creating the folder if needed, before importing. If you stage the file locally first, put it under `{workspace.local_path}/` then upload to Drive. When a test session is active and a CSV is already in that Extracts folder, use it.
- **Starting sheet.**
  - **If this month's sheet already exists** (re-import, e.g. after Test Phase 3 staged a new CSV): open it; clear the raw CSV data area (and any prior reconciliation column data that would be stale relative to a full CSV replace) on the transactions tab before pasting the new CSV; keep headers and reference tabs. Do **not** re-seed unpaid rows from the previous month (avoid wiping operator edits / Find Unpaid state). Do not create a second sheet for the same month unless the operator asks.
  - **If this month's sheet does not exist (new month):** create it from the **versioned template**, then overlay lookups and open unpaid Summary rows from the prior month when present. Never copy the whole previous workbook.
    1. Read `{templates.reconciliation_sheet_version}` from `config/product.yaml` (e.g. `1.0.0`).
    2. Open Drive folder `{templates.reconciliation_version_folder_id}`. Confirm the folder’s **name equals** that version string. If the folder is missing, inaccessible, or named differently → **stop**. Tell the operator in plain language that this skills pack needs template version `{templates.reconciliation_sheet_version}`, how to open/request access to that folder, and to retry Import. Do not invent a blank workbook or use a different version folder.
    3. Resolve the template Google Sheet inside that folder: prefer `{templates.reconciliation_sheet_id}` when that file is in the folder; otherwise list the folder and pick the native Google Spreadsheet. If none → **stop** (same plain-language access / missing-template guidance). Do **not** edit the source template.
    4. Drive **`copy_file`** that Sheet into this month's folder under `{drive.root_path}/{drive.accounts_folder}/{drive.year_folder_pattern}/{drive.month_folder_pattern}/`. Set the copy’s name to `{drive.sheet_title_pattern}` (fill `{YYYYMM}` with the statement month and `{company_name}` with `{company.name}`). The template is already a **native Google Sheet** — do **not** upload or convert an `.xlsx`.
       - If `copy_file` fails (permission, not found, or access denied): **stop**. Tell the operator to open `{templates.reconciliation_sheet_url}`, ensure they can view the file (request access if needed), then retry Import.
    5. **Lookup tabs from previous month (when present).** Look for the previous month's reconciliation sheet in that month's folder (`{drive.month_folder_pattern}` under its own `{drive.year_folder_pattern}`). For January, the previous month's folder is in the previous year's folder.
       - **If a previous month's sheet exists:** copy **data rows only** (keep the new template’s header row and layout) from these tabs into the new workbook: `Categories` (including Type, Invoice Required), `Counterparties`, `Counterparty-Match`, `Counterparty-Category`, and `Email matching`. Do **not** copy Bank / transactions data, raw CSV, Missing Expense/Revenue, Expenses by Category, or Config from last month. Never modify the previous month's sheet.
       - **If no previous month's sheet:** leave the template’s empty/default lookup tabs as copied.
    5b. **Unpaid Summary rows from previous month (when present; new month only).** After the lookup overlay, if a previous month's sheet exists:
       1. On the prior sheet’s **Summary** tab, locate **Unpaid Expense Invoices** and **Unpaid Revenue Invoices** by **title / header text** (not fixed cells). Expected expense headers: **Date | Counterparty | Amount | Ref | Invoice | Paid | Date Paid | Status | Note**. Expected revenue headers: **Date | Counterparty | Amount | Ref | Invoice | Reminder Sent | Date Reminder Sent | Status | Note**.
       2. Read every non-blank data row under those headers (all columns).
       3. On the **new** workbook Summary, keep the template title and headers for both unpaid blocks. Insert sheet rows as needed so there is room for the carried expense rows **plus exactly one blank gap row** before Unpaid Revenue (same layout rules as Find Unpaid / Match). Never overwrite Missing / Expenses by Category blocks.
       4. Write carried values (do not invent amounts or links):
          - Expense: Date, Counterparty, Amount, Ref, Invoice hyperlink, Paid checkbox, Date Paid, Note
          - Revenue: Date, Counterparty, Amount, Ref, Invoice hyperlink, Reminder Sent checkbox, Date Reminder Sent, Note
          - Preserve Invoice hyperlinks (filename-labeled when possible); dates as real dates with number format **`d-mmm`**; amounts as numbers; Paid / Reminder Sent as boolean checkboxes
       5. **Status:** do **not** copy static Status text. Write Config-label-based formulas on the **new** sheet (same pattern as Find Unpaid Invoices): Paid / Reminder Sent wins; else grace `pending` vs `unpaid` using **Today** and expense/revenue grace labels on this workbook’s Config (template defaults — do **not** copy prior Config values). Prefer absolute `Config!$B$n` cells found beside each label at write time.
       6. Format unpaid **data** cells as **Arial 10 regular** with **white / none** background. Keep title/headers even when a side has zero rows (empty shell).
       7. Remember counts of carried expense and revenue unpaid rows for the Report. Find Unpaid Invoices remains authoritative later for settlement, Status rewrite, prior-month clear, and PDF moves — this step is a **seed** for early visibility only.
       - **If no previous month's sheet** (or unpaid blocks are empty): leave the template’s empty unpaid shells as copied.
    6. The template already has the required tabs, header rows, and layout: the transactions tab named `{drive.sheet_tab}` (template / profile default: `Bank Transactions`), `Counterparties`, `Categories` (including a **Type** column), `Counterparty-Match`, `Counterparty-Category`, `Email matching`, `Config`, and `Summary` (including unpaid tables). Do not change the template's formatting on the source file.
    7. If the new copy is somehow missing the `Summary` tab or the Categories `Type` column, add a minimal unstyled tab or column with the expected headers so later skills can run. Do not invent decorative formatting.
    8. On the transactions tab, the raw CSV header row is already present to the right of the reconciliation columns (typically K–N: `Date` | `Merchant` | `Amount` | `Description`). When importing (section 3), write CSV **data** under those headers on the first empty row beneath them; do not duplicate that header row unless the layout differs.

## 2. Inspect the layout before writing

- Tabs used: the transactions tab, `Categories`, `Counterparty-Match`, `Counterparties`, `Counterparty-Category`, `Email matching`, and `Summary`. Tab names can change, so check them each time.
- **Transactions tab.** Start from `{drive.sheet_tab}` in the profile (current template name: **`Bank Transactions`**). If that exact tab name is not present, find the tab that holds the reconciliation columns (Date, Counterparty, Category, Credit, Debit, Invoice, and the other headers below). Older sheets may still be named `Bank`. Use the tab you find for the rest of the run; do not rename it unless the operator asks.
- Read the transactions tab and **locate the header row by column names**, not by assuming it is row 1 (a title row may sit above it). Expected headers: Date | Counterparty | Category | Credit | Debit | VAT | Ref | Invoice | Notes | Source, then the raw CSV area to the right (typically K onward). Notes and Source may be swapped; still key off the header text. If an older sheet still has `Recipient / Payer`, treat that column as Counterparty (rename the header when practical). Do **not** rename `Ref` to `Invoice` — `Ref` is the invoice reference number; `Invoice` holds the Drive file link.
- For this skill, you only need the raw CSV paste area and enough of the layout to avoid writing into the wrong columns.

## 3. Paste the CSV only

- Paste the CSV into the tab starting at the first empty column to the right of the reconciliation columns (column K after the ten headers above; adjust if the layout changed). If the header row already has raw CSV headers there (as in the skill template), keep them and write data on the first empty row beneath. Otherwise put headers in the header row and data on the next row. Write numbers as numbers and dates as real dates with number format **`d-mmm`** (e.g. 10-Nov).
- **Do not** fill Date, Counterparty, Category, Credit, Debit, VAT, Ref, Invoice, Notes, or Source in this skill. Leave those for [`categorise-bank.md`](categorise-bank.md) and [`match-invoices.md`](match-invoices.md).
- Clear any leftover raw-CSV junk in rows below the last imported data row.

## 4. Report and stop

**Nested** (invoked by Reconcile / a test orchestrator that continues): skip chat Report and the “run Categorise next” line; optional `import_complete` milestone to local JSONL only; continue to the parent’s next step.

**Standalone** (this skill is the top-level request): after work completes, flush the Logs Sheet once per [`rules/action-recording/action-recording.md`](../../rules/action-recording/action-recording.md) (JSONL already written live), then post the report in chat:

- Report the sheet link, the Extracts CSV used, and the imported row count.
- Confirm reconciliation columns were left untouched.
- If this was a **new** month and prior unpaid rows were seeded, say how many **Unpaid Expense** and **Unpaid Revenue** rows were carried from the previous month (zero is fine to omit or state briefly).
- Keep the handback non-technical — do **not** mention Apps Script or `.gs` files.
- Tell the operator to run **Categorise bank data** next ([`categorise-bank.md`](categorise-bank.md)).
